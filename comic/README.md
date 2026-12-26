# JM Reader 维护文档

单文件静态漫画阅读器：输入章节图片 ID 或漫画名，连续滚动或单页阅读，自动还原 JM 的切片打乱图，页数来自官方 API，API 与图片域名都支持失败自动切换，可导出 ZIP / PDF。

- 入口文件：`index.html`
- 无构建、无后端、无框架（只引 Bootstrap 5 CSS；ZIP / PDF 都是手写的，不引第三方库）
- 目标浏览器：现代 Chromium / Edge（用到 `IntersectionObserver`、`AbortController`、`canvas.toBlob("image/webp")`、`URL.createObjectURL`、`createImageBitmap`、`CompressionStream`；`showSaveFilePicker` 有则流式写盘，没有就退回内存分片）

---

## 1. 快速开始

1. 打开 `index.html`（本地 `file://` 或任意静态托管均可）。
2. 输入章节图片 ID，例如 `1224005`，点「阅读」；或输入漫画名，点「阅读」搜索。
3. 默认「滚动」（连续滚动）；切到「单页」后底部出现上一页/下一页。

输入框按内容分流：
- **纯数字** → 当作章节图片 ID 直接阅读。
- **含 `/photos/<id>` 或 `/album/<id>` 的链接** → 提取数字直接阅读。
- **其他文本** → 走站内搜索，结果列表点击后进入阅读。

> 搜索命中的是**作品 ID**。单章节作品的作品 ID 与图片 ID 相同，点开即可读；多章节作品（`/album/<id>` 下有多话）目前只会按作品 ID 去取图，可能只读到第一话或直接报错，尚未做章节选择。

> 输入的是**章节图片 ID**，也就是 `/media/photos/<id>/` 里那串数字。单行本的作品 ID 通常等于它；多章节作品每一话有独立 ID，作品 ID 不能直接用。

### URL 同步与直达

地址栏始终对应页面当前状态，只有三种规范形态：

| 状态 | URL |
| --- | --- |
| 空白首页 | `/comic/` |
| 阅读 | `/comic/<图片 ID>`，例如 `/comic/1224005` |
| 搜索 | `/comic/?q=<关键词>`，第 2 页起追加 `&p=n`，如 `?q=mana&p=2` |

- 手动输入 ID、点搜索结果、深链打开：请求发出前就把地址写成 `/comic/<id>`，刷新/分享都指向同一本；加载失败也保留该地址，刷新或重试仍针对同一本。
- 提交搜索或翻页：立刻写成 `?q=<词>`（第 1 页省略 `p`）；搜索失败、无结果也保留，刷新可重试；`p` 超出末页时按实际末页修正。
- 关闭搜索：回到进入搜索前的阅读地址，之前没读过则回 `/comic/`。刷新直接打开搜索时没有“上一本”，关闭回 `/comic/`。
- 旧入口 `/comic/<id>/`、`/comic/#<id>`、`/comic/?id=<id>` 仍可用，解析后立刻规范化为 `/comic/<id>`。
- 空 `q`、无效 `id`、多余的 `q` / `p` / hash 会被清掉；无有效内容时回到 `/comic/`。
- 当前页码、滚动位置、滚动/单页视图、导出状态不写入 URL，刷新不还原。
- 所有写入都走 `history.replaceState`，不增加历史记录；浏览器后退会离开站点，不能回退阅读/搜索状态。

`/comic/1224005` 没有对应文件，GitHub Pages 会返回站点根目录的 `404.html`。该页面用 `fetch("/comic/index.html")` 取回阅读器，再用 `document.open()/write()/close()` 写入当前文档，所以地址栏保持 `/comic/1224005`，由 `index.html` 自己从 `location.pathname` 读出 ID 并调用 `start()`。

> 代价：首次请求是 404，页面会多一次 `index.html` 请求，且依赖 `document.write`。要彻底消除 404 和这次额外请求，只能换支持 rewrite 的托管（Netlify / Cloudflare Pages / Vercel，配 `/* /comic/index.html 200`）。本地静态服务器没有 rewrite 时刷新 `/comic/<id>` 会 404，测试请走 GitHub Pages 或加本地 404 回退。

---

## 2. 目录与部署

```
index.html      # 全部代码（HTML + CSS + JS）
README.md        # 本文档
```

站点根目录还需要一个 `404.html`（与 `comic/` 同级），用于 `/comic/<id>` 的深链加载；它不是 `comic/404.html`。可选在仓库根目录放一个空的 `.nojekyll`，跳过 Jekyll 构建（本仓库目前没有 `_` 开头的目录，非必需）。

直接静态托管即可，没有构建步骤。Bootstrap 只用了 CSS：

```html
https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css
备用：https://cdn.bootcdn.net/ajax/libs/twitter-bootstrap/5.3.3/css/bootstrap.min.css
```

CSS 加载失败时退化为无样式页面，功能仍可用（折叠/按钮样式会变）。

---

## 3. 整体结构

```
顶部：ID / 关键词输入 / 视图选择 / 阅读按钮
导航：标题 + ZIP / PDF 导出按钮（无图时禁用）
中部：#reader
        ├─ #pages        连续滚动：每页一个 .page 容器
        ├─ #single       单页：一个 <img> + 状态文字
        └─ #searchPanel  搜索：结果列表 + 翻页
底部：#exportBar  导出进度 + 取消（仅在导出时出现）
      #prevBtn / 页码 / #nextBtn
```

两种视图共用同一份图片缓存，切换视图不会重新下载或重新解码。

数据流：

```
输入 ID
  → fetchChapterImages(aid)          取 images 数组（页数 + 文件名）
  → 建 N 个正方形占位 div
  → IntersectionObserver 懒加载
  → getPageImage(page)
       → loadImageWithHosts()         图片域名失败自动切换
       → decodeToCanvas()             切片倒序还原（需要时）
       → canvas.toBlob(webp, 0.95)    得到 blob URL
  → <img> 渲染
  → 滚动时按可见面积更新页码
  → 超过缓存上限时淘汰远页
```

---

## 4. 官方 API（取页数）

搜索（按漫画名找车号）用的 `/search` 接口单独记在 [api-search.md](api-search.md)，签名/解密与本节的 `/chapter` 相同。

### 请求

```
GET https://www.cdnutc.club/chapter?id=<photo_id>&v=<unix_ts>
headers:
  token:      md5(<unix_ts> + "185Hcomic3PAPP7R")
  tokenparam: "<unix_ts>,2.1.13"
```

常量在代码里：

```js
const API_TOKEN_SECRET = "185Hcomic3PAPP7R";
const API_VERSION = "2.1.13";
```

### 响应

```json
{ "code": 200, "data": "<base64 密文>" }
```

解密步骤：

1. `data` 做 base64 解码。
2. AES-256-ECB 解密，key 为 `md5(<同一个 unix_ts> + "185Hcomic3PAPP7R")` 的 32 字节 ASCII。
3. 去掉 PKCS#7 填充。
4. `JSON.parse`，得到：

```js
{
  id, name, series, tags, series_id, images: ["00001.webp", ...],
  addtime, real_link, is_favorite, liked
}
```

- `images.length` 就是总页数。
- `images` 里的文件名直接用于拼图片地址（不假设一定是 5 位序号）。

代码位置：`fetchChapterImages()` + `AES.decryptEcb()`。

### CORS

官方 API 会：
- `Access-Control-Allow-Origin` 回显请求的 Origin（`file://` 下回显 `null`）
- 预检允许 `Token`、`Tokenparam` 头

所以静态页面能直接 `fetch`。如果换的新域名不支持 CORS，浏览器会直接失败，需要换域名或加代理。

### 域名与失败切换

```js
const API_HOSTS = [
  "https://www.cdnutc.cc",
  "https://www.cdngwc.net",
  "https://www.cdngwc.club",
  "https://www.cdnutc.club", // /search 可用，/chapter 返回空 images
];
```

- 按顺序尝试，单域名 8 秒超时（`AbortController`）；5xx / 网络错误同域名先自动重试一次。
- `/chapter` 返回的 `images` 为空也视为该域名失败，继续换下一个（有的镜像就是 200 + 空列表）。
- 成功后记住 `apiHost`，下次优先使用（只在当前页面会话内，不持久化）。
- 全部失败：页面显示统一失败卡片，可点「重试」。

---

## 5. 图片解码（切片还原）

### 是否打乱

```js
function getNum(aid, filename) {
  if (aid < 220980) return 0;        // 旧作品：没有打乱
  if (aid < 268850) return 10;
  const x = aid < 421926 ? 10 : 8;
  const digest = md5(String(aid) + filename);
  return (digest.charCodeAt(31) % x) * 2 + 2;
}
```

- `filename` 是去掉扩展名的页码（`00001.webp` → `00001`）。
- 阈值/公式来自 `jmcomic` 库（`JmImageTool.get_num`）。
- `scramble_id` 理论上应从作品页面 HTML 的 `var scramble_id = ...` 取，但该 HTML 接口没有 CORS，浏览器取不到，所以旧作品统一按默认阈值 `220980` 处理。

### 还原

把图横向切成 `num` 条，**倒序**拼回，`over = h % num` 补到第一条：

```js
const over = h % num;
for (let i = 0; i < num; i++) {
  let move = Math.floor(h / num);
  const ySrc = h - move * (i + 1) - over;
  let yDst = move * i;
  if (i === 0) move += over;
  else yDst += over;
  ctx.drawImage(img, 0, ySrc, w, move, 0, yDst, w, move);
}
```

- 解码画在 `<canvas>` 上，再 `toBlob("image/webp", 0.95)`。
- 图片 `<img>` 必须带 `crossOrigin="anonymous"`，且 CDN 返回 `Access-Control-Allow-Origin`；否则 canvas 被污染，`toBlob` 会失败。
- `num === 0` 的页不经过 canvas，直接用 CDN 原图 URL。

---

## 6. 图片域名与失败切换

```js
const IMAGE_HOSTS = [
  "https://cdn-msp.jmdanjonproxy.vip/media/photos/",
  "https://cdn-msp3.jmapiproxy3.cc/media/photos/",
  "https://cdn-msp.jmdanjonproxy.xyz/media/photos/",
  "https://cdn-msp.jmapiproxy3.cc/media/photos/",
  "https://cdn-msp2.jmapiproxy1.cc/media/photos/",
  "https://cdn-msp12.jmdanjonproxy.xyz/media/photos/",
  "https://cdn-msp3.jmdanjonproxy.vip/media/photos/",
  "https://cdn-msp3.jmapiproxy1.cc/media/photos/",
];
```

`loadImageWithHosts(aid, name)`：

- 从 `imageHost`（上次成功的下标）开始，失败依次尝试下一个，成功后更新 `imageHost`。
- 全部失败：该页显示「加载失败」；滚出再滚回来（或切视图）会重新尝试。
- 图片域名没有超时控制，依赖浏览器的图片加载失败。

---

## 7. 视图与交互

### 连续滚动（默认）

- `#reader` 是滚动容器，`#pages` 最大宽度 860px 居中。
- `#pages` 是纵向 flex，`gap: 8px`，页与页之间留一道间隔，图片不再上下紧贴；单页模式隐藏 `#pages`，不受影响。
- 每页先渲染成正方形占位 `div`（`aspect-ratio: 1/1`），图片加载后改成真实宽高比。
- 懒加载：`IntersectionObserver`，`rootMargin: "100% 0px"`，进入视口前后各一屏开始加载。
- 页码：滚动时用 `requestAnimationFrame` 计算每页与视口的重叠面积，取最大的一页。
- 输入：原生滚轮 / 触屏滑动。没有键盘翻页、没有点击左右区域。

### 单页

- 只显示当前页，`#single` 最大宽度 860px，图片按容器等比缩放。
- 底部显示「上一页 / 页码 / 下一页」，首页/末页自动禁用。
- 翻页只改 `state.cur`，不涉及滚动位置。
- 加载完成后预取下一页。

### 视图切换

- 滚动 → 单页：取当前可见页，显示它。
- 单页 → 滚动：滚到当前页位置，并主动加载当前页 ±1；同时清掉 `#singleImg` 的 `src` 释放隐藏位图。

### 加载与失败

- 取页数失败：读区显示统一失败卡片（一句话说明 + 建议操作 + 重试），滚动和单页模式共用，重试直接重跑 `start()`。
- 单张图失败：该页占位里显示紧凑卡片「第 N 页没加载出来」+ 建议 + 重试，只重载这一页。
- 单页模式失败：`#single` 上覆盖同样的紧凑卡片，底部翻页仍可用，可以直接翻走。
- 搜索失败 / 无结果：复用同一个组件（`compact`），失败给「重试」，无结果只给一句说明和建议。
- 5xx 和网络错误会在同一域名自动重试一次（间隔 600ms），偶发失败通常不会露出来。
- 超时：API 单域名 8 秒，图片 10 秒。

---

## 8. 缓存与内存

### 两层结构

```js
state.meta       // page -> { w, h }，永不淘汰，用于淘汰后保持 aspect-ratio
state.imageCache // page -> { url, revoke, size }，参与淘汰
state.imageLoading // page -> Promise，防并发重复加载
```

- 解码页：`url` 是 WebP blob URL，`revoke: true`，`size` 是 `blob.size`。
- 未解码页：`url` 是 CDN 原图地址，`revoke: false`，`size: 0`。
- 淘汰时把 `meta` 的宽高写回容器，所以页面高度不变、滚动不跳。

### 上限与淘汰

```js
const CACHE_MAX_PAGES = 30;
const CACHE_MAX_PIXELS = 48e6; // ≈192MB RGBA
const KEEP_BACK = 5;
const KEEP_AHEAD = 7;
```

先纠正一个直觉：**吃内存的不是 blob，是解码后的位图。**

- 一页 webp blob 只有 150–600 KB，30 页加起来不到 10 MB；
- 同样一页解码成位图是 `w * h * 4` 字节，800×1200 就是 3.8 MB，30 页 115 MB。

所以这里按 **页数 + 像素总量** 双阈值，不再按字节。页数只为控 DOM 节点，像素才代表真实内存。

`maybeEvict()`：

- 淘汰排序键：`(窗口外 ? 0 : 1e6) + 离当前页的距离`，降序取最远的先丢。
- 窗口外（`cur-5` ~ `cur+7`）永远优先；窗口内实在超预算时也会被丢，否则预算形同虚设。
- 不淘汰：当前页、`state.visible` 里的页、正在加载的页。**这一条是安全底线**——被淘汰的 `<img>` 会从 DOM 移除，而 IntersectionObserver 不会因为「空壳又需要图」而重触发，结果是永久空白方块。
- 淘汰动作：先 `block.replaceChildren()` 移除 `<img>`，再 `revokeObjectURL`，最后删缓存项。

触发点：每页加载完成、当前页变化、单页加载完成、视图切换。

### 已知边界

- 48M 像素 ≈ 192MB 解码内存，低端机可以把 `CACHE_MAX_PIXELS` 降到 `30e6`。
- 像素按 `w * h` 估，不含浏览器自己的解码缓存和图层开销。
- 快速长距离滚动时，中间页可能没有进入过视口而保持占位，滚回去才会加载。

---

## 9. 导出（ZIP / PDF）

顶部右上两个按钮，取到图片列表后才可用。ZIP 存图，PDF 归档。

### 为什么要独立管线

不能复用 `getPageImage()`：

1. `CACHE_MAX_PAGES = 30` 装不下一整章；
2. 更致命的是 `maybeEvict()` 会 `revokeObjectURL`。导出跑到一半时滚动触发了淘汰，手里的 blob URL 当场失效，导出静默失败。

所以导出走独立管线：`fetch` 原始字节 → `createImageBitmap` → 还原 → 编码，全程不写 `state.imageCache`、不建常驻 `<img>`。

`ImageBitmap` 是唯一能确定性释放解码内存的对象（`close()` 立刻归还），`<img>` 只能等 GC。

### 内存纪律

- 并发 2（`EXPORT_CONCURRENCY`），峰值只有两页位图；
- 每页 `bmp.close()`，canvas 用完 `width = height = 0`；
- 取消或失败时，在途页的 canvas 一并释放；
- 桌面用 `showSaveFilePicker()` + `createWritable()` 边生成边落盘，内存 O(1)；不支持的环境退回内存分片 + `a.download`。

### ZIP

只做 STORE，不做 deflate——webp/jpeg 本身已是压缩数据，deflate 收益接近 0。

- 手写约 90 行：CRC32 查表、本地头、中央目录、EOCD，不引 fflate / JSZip。
- 文件名 `00001.webp`，扩展名按实际 MIME 决定。
- `getNum() === 0` 的页（旧作品不打乱）**直接写原始字节，零损失**；打乱的页必须还原后重编码 webp 0.95。

实测 31 页作品 `1224005`：31 个条目，`unzip -t` 无错，17.5 MB，约 25 秒。

### PDF

手写 PDF 容器，不引 jsPDF / pdf-lib。图片对象直接塞字节，不经过额外编码库。

| 页类型 | 滤镜 | 色彩空间 | 说明 |
| --- | --- | --- | --- |
| 近似灰度 | `/FlateDecode` | `/DeviceGray` | 原始像素 + zlib，**无损** |
| 彩色 | `/DCTDecode` | `/DeviceRGB` | `toBlob("image/jpeg", 0.92)` 字节直通 |

- 灰度判定：逐像素看 `|r-g| + |g-b| <= 16`，全过即灰度。漫画绝大多数是灰度，这部分拿到无损；彩页自动退回 JPEG，避免 Flate 把单页撑到 3 MB。
- **为什么不全用 JPEG**：JPEG 是 8×8 DCT 块编码，漫画的网点（screentone）是高频信号，会糊成灰块或起摩尔纹，线条边缘还有振铃。q=0.92 在照片上看不出，在漫画上看得出。
- 页宽统一映射到 600pt，高度按图片比例算，阅读器「适合宽度」时每页缩放比一致。
- 对象号固定：1 Catalog、2 Pages，第 i 页从 `3+(i-1)*3` 开始。所以 `/Pages` 的 `/Kids` 能在写第一页之前就定好。

实测同一作品：31 页、96 个对象，xref 偏移全部可解析、每个 `/Length` 与流实际长度逐一吻合，27.1 MB，约 28 秒。其中 22 页灰度走 Flate，9 页彩色走 JPEG。

比 ZIP 大是正常的：灰度 Flate 无损，一般比 webp 0.95 再大 30–60%；彩页 JPEG 又叠一次有损。

### 失败与取消

- 单页失败在 `fetchBlob` 内部换域名重试，仍失败就**整体中止**并指出页码。不做跳过——缺页比失败更难发现。
- 取消 / 中途切换作品：`AbortController` 贯穿全管线，写了一半的文件走 `sink.abort()` 丢弃。
- 进度条显示「已完成/总页数 · 已写体积」，随时可取消。

### 文件名

`<aid>_<标题>_<页数>p.zip`。标题里的 `\ / : * ? " < > |` 和控制字符替换为空格，截断到 40 字。

---

## 10. 状态与函数索引

### `state`

| 字段           | 说明                   |
| -------------- | ---------------------- |
| `aid`          | 当前章节图片 ID        |
| `title`        | 章节标题（导出文件命名用） |
| `images`       | API 返回的文件名数组   |
| `exporting`    | 是否正在导出（禁用按钮） |
| `mode`         | `scroll` / `page`      |
| `blocks`       | `.page` DOM 数组       |
| `visible`      | 与视口相交的页码 `Set` |
| `imageCache`   | 图片缓存               |
| `imageLoading` | 加载中的 Promise       |
| `meta`         | 页码 → 宽高            |
| `observer`     | IntersectionObserver   |
| `cur`          | 当前页                 |
| `seq`          | 作品加载序号（防串台） |
| `singleSeq`    | 单页渲染序号           |
| `search`       | 搜索：`q` / `page` / `total` / `items` / `seq` / `scrollTop` / `cache` |

### 主要函数

| 函数                            | 作用                              |
| ------------------------------- | --------------------------------- |
| `md5(str)`                      | MD5，用于 API token 和切片数      |
| `AES.decryptEcb(bytes, key)`    | AES-256-ECB 解密                  |
| `getNum(aid, filename)`         | 计算切片数，0 表示不还原          |
| `decodeToCanvas(img, num)`      | 切片倒序还原                      |
| `fetchApi(buildPath)`           | 域名轮换 + token + 超时 + 解密，返回 JSON |
| `classifyError(e)`              | 异常 → 一句话说明 / 建议操作     |
| `renderFailure(opts)`           | 统一失败卡片：screen / compact / inline |
| `showReaderFailure(e)`          | 整屏失败 + 重试                   |
| `showSingleFailure(page)`       | 单页失败卡片                      |
| `fetchChapter(aid)`             | 调 `/chapter`，返回整个对象（含 `name`） |
| `parseAid(raw)`                 | 从输入/URL 提取作品 ID              |
| `parseUrlState()`               | 解析地址栏：`?q=` 优先，其次路径/hash/`?id=` |
| `canonicalUrl(target)`          | 生成规范 URL（首页/阅读/搜索）      |
| `syncUrl(target)`               | 唯一 URL 写入出口，`replaceState`   |
| `searchComics(q, page)`         | 调 `/search`，返回原始数据        |
| `runSearch(q, page)`            | 搜索入口：立刻同步 URL，缓存 / 渲染 |
| `openAid(id)`                   | 点搜索结果进入阅读                |
| `closeSearch(opts)`             | 关闭面板，恢复滚动位置与阅读/首页 URL |
| `tryImageHosts(load)`           | 图片域名轮换，成功后记住域名      |
| `loadImageWithHosts(aid, name)` | 阅读用：取 `<img>`                |
| `loadImageBlob(aid, name, sig)` | 导出用：取原始字节                |
| `getPageImage(page)`            | 取图（缓存 / 下载 / 解码 / blob） |
| `loadPage(page, block)`         | 滚动模式渲染单页                  |
| `showSingle(page)`              | 单页模式渲染                      |
| `maybeEvict()`                  | 缓存淘汰（按页数 + 像素）         |
| `updateCurrentPage()`           | 可见面积最大页作为当前页          |
| `start()`                       | 阅读入口                          |
| `exportChapter(kind)`           | 导出入口：`zip` / `pdf`           |
| `exportPageBlob(...)`           | 导出 ZIP 的一页                   |
| `exportPageCanvas(...)`         | 导出 PDF 的一页（返回 canvas）    |
| `runPages({...})`               | 保序 + 并发的取图循环             |
| `openSink(...)`                 | 文件流 / 内存分片两种写入目标     |
| `encodeImageStream(canvas)`     | 灰度 → Flate，彩色 → JPEG         |

---

## 11. 已知限制

1. **依赖 JM 的私有 API**：`APP_VERSION`、`APP_TOKEN_SECRET`、加密方式、`/chapter` 路径都可能随 App 更新变化。
2. **镜像域名写死**：失效需要手动更新 `API_HOSTS` / `IMAGE_HOSTS`。
3. **`scramble_id` 是近似值**：无法从浏览器读取真实值，旧作品按 `220980` 处理；如果 JM 调整规则，图片会还原错误。
4. **强依赖 CORS**：API 和图片 CDN 都必须允许跨域；新域名不支持 CORS 时页面无法工作。
5. **只恢复阅读/搜索目标**：刷新按 URL 恢复作品 ID 或搜索词/页；视图、滚动位置、输入草稿以及图片/API 域名记忆全部重置（域名只记在内存）。
6. **导出要重新下载**：不复用阅读缓存（会被淘汰掉），长章节要走一遍完整流量。
7. **打乱的页导出必然二次有损**：只能还原后重编码，未打乱的页才能原样输出。
8. **PDF 不承诺打印质量**：800px 宽的图铺满 A4 只有 97 DPI，源图就那么大。
9. **无 RTL / 双页模式**：只有连续滚动和单页两种视图。
10. **WebP 0.95 有损**：文字漫画基本无损，但不等于原图。
11. **Bootstrap CDN 依赖**：加载失败会失去样式（功能不受影响）。
12. **单页模式没有滚轮翻页**：只能点底部按钮。
13. **搜索只有站内范围**：固定 `main_tag=0`、`o=mr`，没有分类/排序筛选；结果不显示封面（接口 `image` 为空）。
14. **搜索结果上限 10000 条**：`total` 封顶，对应最多 125 页。
15. **搜索缓存只在内存**：`Map` 上限 30 页，刷新即失；打开结果后没有「返回上一页结果」，输入框已被结果 ID 覆盖，需要重新输入关键词（命中内存缓存则秒开）。

---

## 12. 维护指南

### 换 API 域名

改 `API_HOSTS` 数组，保持顺序即优先级。新域名必须：

- 支持 `/chapter?id=<id>&v=<ts>`
- 返回 `{"code":200,"data":"..."}`
- 允许 CORS 预检头 `Token`、`Tokenparam`
- 接受相同的 token 算法

### 换图片域名

改 `IMAGE_HOSTS`，路径格式必须是 `<域名>/media/photos/`。域名必须返回 `Access-Control-Allow-Origin`，否则 canvas 无法 `toBlob`。

### App 版本 / 密钥更新

从 `jmcomic` 库的 `jm_config.py` 取最新值：

```python
APP_VERSION = "2.1.13"
APP_TOKEN_SECRET = "185Hcomic3PAPP7R"
```

同步改 `API_VERSION` 和 `API_TOKEN_SECRET`。`APP_DATA_SECRET` 目前与 `APP_TOKEN_SECRET` 相同。

### 调整缓存

改 `CACHE_MAX_PAGES`、`CACHE_MAX_BYTES`、`KEEP_BACK`、`KEEP_AHEAD`。改大更流畅但更吃内存；改小更容易重新加载。

### 新增视图

1. `#reader` 下加容器，CSS 用 `body.view-xxx` 控制显隐。
2. `viewSelect` 加 `<option>`。
3. `viewSelect` 的 change 里分支处理，复用 `getPageImage`。
4. 切换时保证 `state.cur` 连续。

### 调试

- `state`、`exportChapter`、`openSink` 都是顶层声明，DevTools 控制台可直接读写：`state.imageCache.size`、`exportChapter("zip")`。
- Network 面板过滤 `chapter` 可看 API 请求头/响应；`media/photos` 可看图片域名。
- 图片花屏/错位：先确认 `aid`、`num`、文件名是否正确，再用单独的 Python 脚本按同样算法解一遍对比。

---

## 13. 测试清单

| 用例              | 预期                                 |
| ----------------- | ------------------------------------ |
| `1224005`         | 31 页；第 1 页切片 14，正常还原      |
| `10000`           | 25 页；旧作品不还原，直接显示原图    |
| `/comic/1224005`  | 地址保持，输入框 `1224005`，开始加载 |
| `/comic/1224005/` | 地址规范化为 `/comic/1224005`         |
| `/comic/#1224005` / `/comic/?id=1224005` | 地址规范化为 `/comic/1224005`，开始加载 |
| `/comic/?id=abc` / `/comic/?q=` | 地址规范化为 `/comic/`，不发起请求 |
| 首页手输 `1224005` | 地址立刻变 `/comic/1224005`，刷新仍加载同一本 |
| `/comic/1224005` 手输 `10000` | 地址变 `/comic/10000`，刷新不回旧书 |
| 输入 `mana`       | 立刻 `?q=mana`；面板显示「共 264 条」，每页 40 条，可翻页 |
| 搜索翻到第 2 页   | 地址变 `/comic/?q=mana&p=2`；回第 1 页去掉 `p` |
| 点击搜索结果      | 地址变 `/comic/<id>`，输入框变 ID，开始加载 |
| `?q=mana&p=2`     | 直接打开第 2 页结果，上一页可点      |
| `?q=mana&p=99`    | 实际回退到末页并修正 URL             |
| 搜索后关闭        | 回到 `/comic/`（或进入搜索前的 `/comic/<id>`） |
| 搜索中 / 搜索失败 | URL 保留 `?q=&p=`，刷新可重试        |
| 阅读加载失败      | URL 保留 `/comic/<id>`，重试针对同一本 |
| 空输入 / 切视图 / 翻页 / 导出 | URL 不变                 |
| 全程操作          | `history.length` 不增长（全是 replaceState） |
| `1479098` 第 3 页 | 960×746 横图，切片 8，正常还原       |
| 连续滚动到底      | 页码到 `31 / 31`，无失败请求         |
| 滚动回顶部        | 页码回 `1 / 31`，被淘汰的页重新加载  |
| 单页模式翻页      | 页码变化，首/末页按钮禁用正确        |
| 单页 ↔ 滚动切换   | 保持当前页，不重新下载已缓存页       |
| 屏蔽首个 API 域名 | 自动切到下一个域名，仍能取到页数     |
| 屏蔽首个图片域名  | 自动切到下一个域名，图片仍能加载     |
| 输入非法 ID       | 不发起请求，输入框保持焦点           |
| 搜索无结果        | 提示「没有找到」，不报错也不显示翻页 |
| 搜索输入法回车    | 组合输入期间不触发搜索               |
| 屏蔽全部 API 域名 | 读区出现失败卡片，重试可用，页码显示「加载失败」 |
| 屏蔽全部图片域名  | 每页显示「第 N 页没加载出来」+ 重试   |
| 单页模式图片失败  | 居中失败卡片，上一页/下一页仍可用     |
| 导出 ZIP          | 解压后 31 个 `0000N.webp`，`unzip -t` 无错 |
| 导出 PDF          | 31 页，灰度页 `/FlateDecode`，彩页 `/DCTDecode` |
| 导出中途取消      | 进度条显示「已取消」，不留残文件      |
| 导出时切换作品    | 导出自动中止并提示，新作品正常加载    |
| 无图片时          | ZIP / PDF 按钮禁用                    |
| 搜索时屏蔽 API    | 「搜索失败」卡片 + 重试              |
| 5xx / 网络抖动    | 同域名自动重试一次，不出现失败卡片    |

---

## 14. 安全与合规

- 这是第三方阅读器，内容来自外部站点；请自行确认使用场景与当地法规。
- `APP_TOKEN_SECRET` 是客户端公开常量，不是服务端密钥；不要把它当成安全边界。
- 页面不收集、不上传任何用户数据；所有请求直接发往 JM 的 API 和 CDN。
- 不使用 localStorage / Cookie，不会在本地留下阅读记录；刷新只按 URL 恢复当前作品或搜索状态。
