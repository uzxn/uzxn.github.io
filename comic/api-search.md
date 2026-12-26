# 搜索接口（按漫画名找车号）

阅读器目前只用了 `/chapter`（见 [README](README.md#4-官方-api取页数)）。搜索是在同一套签名和 AES 解密上多打一个接口，用来把「漫画名」换成「车号」。

禁漫没有公开的官方 API 文档。下面的内容来自 `jmcomic 2.7.12` 源码和 2026-12 的真实请求，属于逆向结论，接口随时可能变。

## 1. 请求

```
GET https://www.cdnutc.club/search?main_tag=0&search_query=<关键词>&page=1&o=mr&t=a
headers:
  token:       md5(<unix_ts> + "185Hcomic3PAPP7R")
  tokenparam:  "<unix_ts>,2.1.13"
  user-agent:  <浏览器 UA>
```

和 `/chapter` 完全一样：同一个 `ts`、同一个密钥、同一个 `API_VERSION`。`ts` 用整数秒，请求成功后的解密也必须用这个 `ts`。

`user-agent` 不能省：Python 默认的 `Python-urllib/3.x`、curl 默认 UA 都会被直接 403，填一个常见浏览器 UA 即可。浏览器 `fetch` 自带 UA，不用管。

### 参数

| 参数 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- |
| `search_query` | 是 | — | 关键词，中文要 URL 编码；支持 `+词` 包含、`-词` 排除，如 `+全彩 +人妻` |
| `main_tag` | 否 | `0` | 搜索范围：`0` 站内、`1` 作品名、`2` 作者、`3` 标签、`4` 角色 |
| `page` | 否 | `1` | 页码，从 1 开始，每页 80 条 |
| `o` | 否 | `mr` | 排序：`mr` 最新、`mv` 观看、`mp` 图片数、`tf` 收藏、`tr` 评分、`md` 评论 |
| `t` | 否 | `a` | 时间：`a` 全部、`t` 今日、`w` 本周、`m` 本月 |

每页 80 条是常量（`jmcomic` 里叫 `PAGE_SIZE_SEARCH`），没有 `page_size` 参数。

`main_tag` 的取值会在响应的 `search_type` 里回显成 `site` / `work` / `author` / `tag` / `character`。实测同一关键词 `mana`：站内 264 条、作者 242 条、标签 3 条、作品名 1 条、角色 0 条——「作品名」范围明显更适合已知标题的场景。

### 等价写法

Python 直接构造请求（AES 用 `pycryptodome`，`pip install pycryptodome`）：

```python
import base64, hashlib, json, time, urllib.parse, urllib.request
from Crypto.Cipher import AES

SECRET = "185Hcomic3PAPP7R"
HOST = "https://www.cdnutc.club"
UA = ("Mozilla/5.0 (Linux; Android 9) AppleWebKit/537.36 "
      "(KHTML, like Gecko) Chrome/91.0.4472.114 Mobile Safari/537.36")

def search(keyword, page=1, main_tag=0, order="mr", t="a"):
    ts = int(time.time())
    token = hashlib.md5(f"{ts}{SECRET}".encode()).hexdigest()
    url = (f"{HOST}/search?main_tag={main_tag}"
           f"&search_query={urllib.parse.quote(keyword)}&page={page}&o={order}&t={t}")
    req = urllib.request.Request(url, headers={
        "token": token, "tokenparam": f"{ts},2.1.13", "user-agent": UA})
    with urllib.request.urlopen(req, timeout=15) as r:
        body = json.loads(r.read())
    key = hashlib.md5(f"{ts}{SECRET}".encode()).hexdigest().encode()
    raw = base64.b64decode(body["data"])
    plain = AES.new(key, AES.MODE_ECB).decrypt(raw)
    return json.loads(plain[:-plain[-1]].decode())

page = search("mana")
print(page["total"], len(page["content"]))
```

## 2. 响应

```json
{ "code": 200, "data": "<base64 密文>" }
```

解密步骤和 `/chapter` 一致：

1. `data` 做 base64 解码。
2. AES-256-ECB 解密，key 为 `md5(<同一个 unix_ts> + "185Hcomic3PAPP7R")` 的 32 字节 ASCII。
3. 去掉 PKCS#7 填充（取最后一个字节 `n`，截掉末尾 `n` 字节）。
4. `JSON.parse`，得到：

```json
{
  "search_query": "mana",
  "search_type": "site",
  "total": 264,
  "content": [
    {
      "id": "1491276",
      "name": "标题",
      "author": "作者",
      "category": { "id": "1", "title": "同人" },
      "category_sub": { "id": "1", "title": "同人" },
      "description": null,
      "image": "",
      "adddate": "2026-02-03",
      "update_at": 1795966275,
      "liked": false,
      "is_favorite": false
    }
  ],
  "y": 0,
  "m": 0
}
```

- `content[].id` 就是本项目的 `aid`（车号），可以直接 `start(id)`。
- 接口分页大小 80，页数 `ceil(total / 80)`；阅读器界面每页 40，按全局下标拼接。
- `total` 实测是整数，但 `jmcomic` 源码注释提示历史上出现过 `null`，取值时做兜底。
- `search_type` 回显搜索范围：`site` / `work` / `author` / `tag` / `character`，和 `main_tag` 0–4 一一对应。
- `y`、`m` 目前恒为 0，未使用；`description`、`category_sub.title` 可能为 `null`；`update_at` 是 unix 秒，`adddate` 是 `YYYY-MM-DD`。

## 3. 边界行为（实测）

| 情况 | 结果 |
| --- | --- |
| 正常关键词 | 200，`total` 为命中总数，`content` 最多 80 条 |
| `page=0` | HTTP 500 |
| `page=99`（超出末页） | 返回最后一页内容（`mana`：24 条），不报错 |
| 空关键词或缺 `search_query` | 200，`total=0`，`content=[]` |
| 纯数字（有效车号） | `total=1`，`content=[]`，多出 `redirect_aid: "1224005"` |
| 结果极多（如「無修正」） | `total` 返回 10000，疑似封顶（125 页） |
| `o`/`t` 换值 | 实测 `total` 不变，可能被服务端忽略，网页端才生效 |
| 偶发 500 | 同一请求重试即可恢复（实测出现过 2 次），按 `/chapter` 的方式重试 |
| 单次耗时 | 1.0–3.8 秒；建议沿用 `/chapter` 的 8 秒超时 |

数字查询的处理：

```python
if data.get("redirect_aid"):
    aid = data["redirect_aid"]      # 直接当车号用，不用翻 content
```

## 4. CORS

和 `/chapter` 一样可以直接从静态页 `fetch`：

- 预检 `OPTIONS` 返回 200，`Access-Control-Allow-Origin` 回显请求的 Origin。
- `Access-Control-Allow-Headers: Content-Type, Authorization, Tokenparam, Token`。
- `Access-Control-Allow-Methods: GET, POST, OPTIONS`，`Allow-Credentials: true`。

注意：预检请求**不要**自己带 `token`/`tokenparam` 头（浏览器不会带），带了可能返回 500；这只是探针写法问题，浏览器行为正常。

## 5. 域名

`comic/index.html` 里的四个域名都能跑搜索（实测）：

| 域名 | `/search` |
| --- | --- |
| `www.cdnutc.club` | 200 |
| `www.cdnutc.cc` | 200 |
| `www.cdngwc.net` | 200 |
| `www.cdngwc.club` | 200 |
| `www.cdngwc.cc` | 404（不在列表里，别加） |
| `www.cdnhjk.net` | 200，但明显慢（3.8s） |

`www.cdnutc.club` 的 `/search` 正常，但 `/chapter` 对任何作品都返回空 `images`，所以在 `API_HOSTS` 里排最后，只当兜底。

沿用 `apiHost` 记忆逻辑即可，不必为搜索单独维护一份域名。

## 6. Python：`jmcomic`

```bash
pip install jmcomic
```

```python
from jmcomic import JmOption, JmModuleConfig

# 可选：跳过启动时的域名探测和取 cookie，快很多，不影响搜索
JmModuleConfig.FLAG_API_CLIENT_AUTO_UPDATE_DOMAIN = False
JmModuleConfig.FLAG_API_CLIENT_REQUIRE_COOKIES = False

client = JmOption.default().new_jm_client()   # 默认 impl='api'
page = client.search_site("mana", page=1)     # = search(q, 1, 0, 'mr', 'a', '0', None)

print(page.total, page.page_size, page.page_count)   # 264 80 4
for aid, title in page:                               # 迭代出 (album_id, title)
    print(aid, title)
```

其他范围（只换 `main_tag`）：

```python
client.search_work("mana")     # 作品名，main_tag=1
client.search_author("mana")   # 作者，  main_tag=2
client.search_tag("無修正")    # 标签，  main_tag=3
client.search_actor("…")       # 角色，  main_tag=4
```

车号直达：

```python
p = client.search_site("1224005")
p.is_single_album      # True
p.single_album.id      # '1224005'
```

需要分类/副分类时只能走网页客户端（移动端接口不支持这两个参数）：

```python
html_cl = JmOption.default().new_jm_client(impl="html")
html_cl.search_site("mana", category="doujin", sub_category="CG")
```

实测结果（`jmcomic 2.7.12`，Python 3.14）：`mana` 命中 264 条、4 页；第 4 页 24 条；作者搜索 242 条；`1224005` 返回 `single_album=True`。前三个 ID 为 `1491276 / 1482019 / 1478503`，和裸接口解密结果一致。

## 7. 网页端搜索（备选）

```
https://18comic.vip/search/photos?main_tag=0&search_query=mana&page=1&o=mr&t=a
分类版：/search/photos/doujin/sub/CG?main_tag=0&search_query=mana&page=1&o=mr&t=a
```

返回 HTML，需要解析列表（`jmcomic` 的 `JmHtmlClient` 用正则处理，结果里通常没有作者）。本机网络下 `18comic.vip` 直接超时，只有 API 域名可达，所以浏览器和脚本都建议走移动端接口。

## 8. 接进本站（已实现）

入口不新增控件：顶部输入框按内容分流。

- 纯数字、或含 `/photos/<id>`、`/album/<id>` 的链接 → 直接阅读（`start()`）。
- 其他文本 → `runSearch(q, 1)`。

面板是 `#searchPanel`，通过 `body.view-search` 切换显隐，仍然放在 `#reader` 里滚。打开前记 `reader.scrollTop`，关闭时恢复，阅读进度不受影响。

结果渲染成列表（标题两行截断 + `#id · 作者 · 分类`），全部走 `textContent`，不拼 HTML。没有封面，因为接口 `image` 是空串。

失败和无结果复用阅读器的 `renderFailure()`（`compact` 变体）：失败带「重试」，无结果只给建议；`classifyError()` 统一把超时 / 403 / 5xx / 解析失败翻译成同一套文案。

分页固定 40/页，只做上一页/下一页；接口每页 80 条，界面页按全局下标拼接。结果按 `q|apiPage` 缓存在内存 `Map` 里，上限 30 页。

URL（统一走 `syncUrl()`，全是 `replaceState`）：

- 提交搜索或翻页时**立刻**同步 `/comic/?q=<关键词>`，第 2 页起带 `&p=n`，第 1 页省略 `p`；搜索失败、无结果也保留，刷新可重试。
- 点结果时 `closeSearch({ restoreUrl: false })` 后 `start()` 立刻把地址写成 `/comic/<id>`。
- 关闭面板回到上次阅读的 `/comic/<id>`；没读过则回 `/comic/`（刷新直接打开搜索时没有“上一本”，关闭也回 `/comic/`）。
- 旧入口 `/comic/#<id>`、`/comic/?id=<id>` 解析后都会立即规范化为 `/comic/<id>`；空 `q`、无效参数会被清掉。
- 当前页码、滚动位置、视图模式不写入 URL。

对应实现（`comic/index.html`）：

| 函数 | 作用 |
| --- | --- |
| `fetchApi(buildPath)` | 域名轮换、token、8 秒超时、解密，返回 JSON |
| `parseAid(raw)` | 从输入/URL 提取作品 ID |
| `parseUrlState()` | 解析地址栏：`?q=` 优先，其次路径/hash/`?id=` |
| `syncUrl(target)` | 唯一 URL 写入出口，`replaceState` |
| `fetchChapterImages(aid)` | `/chapter` → `images` |
| `searchComics(q, page)` | `/search` → 原始 JSON |
| `normalizeSearch(obj)` | 处理 `total` 为 null 和 `redirect_aid` |
| `runSearch(q, page)` | 进入即同步搜索 URL；缓存 / 渲染，`seq` 防串台 |
| `openAid(id)` | 点结果：写输入框、关面板、`start()` |
| `closeSearch(opts)` | 关面板、恢复滚动、回写阅读/首页 URL |

搜索结果全部走 `textContent`，不拼 HTML，标题里的 `<`、引号都会原样显示。

两个已知限制：

- **多章节作品**：搜索返回的是作品 ID。单章节作品可直接读；多章节作品目前只按作品 ID 调 `/chapter`，可能只读到第一话或报错，没有章节选择。
- **不能后退回结果**：搜索→阅读用的是 `replaceState`，浏览器后退会离开站点；输入框也被结果 ID 覆盖，要回结果得重新输入关键词（命中内存缓存则秒开）。要真正的「后退回结果」，得改成 `pushState` + `popstate`。

## 9. 排错

| 现象 | 排查 |
| --- | --- |
| 403 | 多半是没带浏览器 `user-agent`；其次检查 `token` 是否用同一个 `ts` 计算 |
| 500 | 先看 `page` 是否为 0；再看 `tokenparam` 是否 `ts,2.1.13`。都正常就是偶发，重试一次 |
| 解密报错 / JSON 解析失败 | 时间戳跨秒了：重新取 `ts` 再请求，且用新的 `ts` 解密 |
| 中文搜不到 | 关键词是否 `encodeURIComponent` / `quote` |
| `total` 很大但只有 80 条 | 正常，`content` 是单页 |
| 结果里没有作者 | 走的是网页端搜索；移动端接口才有 `author` |

## 10. 参考

- [jmcomic 使用教程 · 搜索本子](https://jmcomic.readthedocs.io/zh-cn/latest/tutorial/0_common_usage/#_4)
- [hect0x7/JMComic-Crawler-Python](https://github.com/hect0x7/JMComic-Crawler-Python)（源码：`jm_client_impl.py` 的 `JmApiClient.search`、`jm_config.py` 的常量）
- [jmcomic-sdk](https://www.npmjs.com/package/jmcomic-sdk)（TypeScript 实现，浏览器端签名/解密可参考）

---

本接口是逆向所得，没有官方承诺；仅用于个人阅读，注意当地法律和站点条款。
