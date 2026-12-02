# Twitter/X Wayback 存档工具 · archive.py

将公开 Twitter/X 账号的历史推文通过 Wayback Machine 完整存档至本地，支持 HTML、图片、视频、头像的批量抓取与增量更新，并生成可供 [IncandescenceReader](https://github.com/sjshb57/IncandescenceReader) 直接读取的索引文件。

> 此项目为 [白炽阅读器 · IncandescenceReader](https://github.com/sjshb57/IncandescenceReader) 的配套存档脚本。  
> 每个人的文字都值得被留存。

---

## 在线访问

本仓库同时是**存档数据仓库**，存档结果已经部署在 GitHub Pages，直接开浏览器就能看，不需要装任何东西：

**主入口** → <https://serenmoon.github.io/IncandescenceArchiver/>

打开后是白炽阅读器网页版，顶部/侧边切换账号。也可以在地址后面加 `?a=账号名` 直接进某个账号：

| 账号 | 直达链接 | 收录条数 |
| --- | --- | --- |
| @Bbzv0186 | <https://serenmoon.github.io/IncandescenceArchiver/?a=Bbzv0186> | 410 |
| @shshu15528 | <https://serenmoon.github.io/IncandescenceArchiver/?a=shshu15528> | 92 |

> 条数会随增量抓取变化，以页面实际显示为准；`?a=` 参数大小写不敏感。

其它入口：

| 用途 | 地址 |
| --- | --- |
| 仓库源码 | <https://github.com/serenmoon/IncandescenceArchiver> |
| Actions 运行记录 | <https://github.com/serenmoon/IncandescenceArchiver/actions> |
| 单账号索引（前端用） | `accounts/{USERNAME}/wayback_snapshots/index.json` |

**更新频率**：每天北京时间 00:00 自动增量（见下文 `update.yml`）。GitHub 的定时任务在高峰期可能延迟几分钟到半小时；打开 Actions 页面看到最近一次「增量更新」变绿即表示已更新。

---

### 附注

> Twitter 存档组织：[TwitterArchiver](https://github.com/TwitterArchiver) 已成立
>
> 如果您想在此留档，请在[此处提交申请](https://twitterarchiver.github.io/home/guestbook.html)

---

## 项目生态

整个体系由「抓取 → 存放 → 阅读」三层构成，本仓库是最上游的抓取层。

```
                 Wayback Machine
                       │
                       ▼
           IncandescenceArchiver          ← 本仓库
           抓取快照 · 下载媒体 · 清洗 · 建索引
                       │
                       ▼
           TwitterArchiver 组织
           140+ 账号仓库 · GitHub Pages 托管
                       │
       ┌───────────────┼───────────────┐
       ▼               ▼               ▼
   网页阅读器      桌面阅读器        Android
twitterarchiver  Incandescence   TwitterArchiverApp
  .github.io        Reader
```

### 工具

| 项目 | 说明 | 技术 / 协议 |
| --- | --- | --- |
| [**IncandescenceArchiver**](https://github.com/sjshb57/IncandescenceArchiver) | 本仓库。存档工具 `archive.py`，从 Wayback CDX 抓快照、下载媒体、清洗 HTML、生成索引 | Python · AGPL-3.0 |
| [**IncandescenceReader**](https://github.com/sjshb57/IncandescenceReader) | 桌面离线阅读器。Electron 打包成免安装的便携应用，多账号切换，更新存档无需重新打包 | Electron · AGPL-3.0 |
| [**TwitterArchiverApp**](https://github.com/sjshb57/TwitterArchiverApp) | Android 客户端。原生推文流、全站视图、日期树、本地书签，另有一套存档管理工具 | Kotlin · AGPL-3.0 |

### 存档

| 仓库 | 说明 |
| --- | --- |
| [**TwitterArchiver**](https://github.com/TwitterArchiver) | 存档组织，每个账号一个独立仓库，各自托管 GitHub Pages |
| [**TwitterArchiver/home**](https://github.com/TwitterArchiver/home) | 门户与聚合数据：账号清单、全站搜索索引、跨账号回复索引 |
| [**TwitterArchiver/search**](https://twitterarchiver.github.io/home/search.html) | 网页版入口，可浏览全部账号与全站搜索 |
| [**TwitterArchiver/guestbook**](https://twitterarchiver.github.io/home/guestbook.html) | 提交想要留档的账号 |

### 相关项目

| 项目 | 说明 |
| --- | --- |
| [**webarchived_tweet_downloader**](https://github.com/gfhdhytghd/webarchived_tweet_downloader) | 另一套抓取工具，除 Wayback 外还支持通过**官方 X API** 拉取时间线、补全回复链与被回复原文，能拿到 Wayback 没存到的内容。其产出可用 `convert` 直接导入本项目格式 |

---

## 数据来源

本工具支持三条数据来源，最终都汇入同一套 `wayback_snapshots/` 结构：

| 来源 | 适用场景 | 入口命令 |
| --- | --- | --- |
| **Wayback Machine** | 公开账号，直接从互联网档案馆抓 | `fetch-cdx` → `fetch-html` → `fetch-media` |
| **webarchived_tweet_downloader 产出** | 需要 X API 补全的内容（回复链、被回复原文、Wayback 未存到的推文） | `convert <dump_dir>` |
| **X 官方数据导出包** | 自己的账号 / 锁推账号，从 X 申请的 GDPR 导出 ZIP | `import-export <export_dir>` |

---

## 目录结构

```
accounts/
  {USERNAME}/
    cdx_data.json             ← fetch-cdx 生成，Wayback CDX 快照清单
    archive.py                ← 本脚本（或从上级目录引用）
    wayback_snapshots/
      html/                   ← 下载的 Wayback HTML 快照
      json/                   ← 从 HTML 提取的推文原始 JSON
      image/                  ← 下载的图片
      video/                  ← 下载的视频
      avatar/                 ← 下载的头像
      index.json              ← build-index 生成，供前端读取
      profile.json            ← 账号信息（需手动维护）
      _log/                   ← 状态系统目录（自动生成）
        archive_index.json    ← 主账本，记录每个 URL 的下载状态
        html_done.txt
        html_failed.txt
        html_failed_all.txt
        image_done.txt
        image_failed.txt
        image_failed_all.txt
        video_*.txt
        avatar_*.txt
        media_*.txt
```

---

## 安装

需要 Python 3.10+。

```bash
pip install requests beautifulsoup4
```

> 解析统一走 `html.parser`，**不需要 lxml**。装了也无妨，只是不会被用到。

---

## 使用方法

所有命令都在账号目录（`accounts/{USERNAME}/`）下执行。

### A. Wayback Machine 流程（公开账号）

```bash
# 第一步：抓取 Wayback CDX 快照清单
python ../../archive.py fetch-cdx {USERNAME}

# 第二步：下载 Wayback HTML 快照（同时提取推文 JSON）
python ../../archive.py fetch-html

# 第三步：下载图片、视频、头像
python ../../archive.py fetch-media

# 第四步：清洗 HTML 路径
python ../../archive.py clean-html

# 第五步：生成前端索引
python ../../archive.py build-index
```

后四步可以用 `all` 一把梭（不含 `fetch-cdx`）：

```bash
python ../../archive.py fetch-cdx {USERNAME}
python ../../archive.py all
```

### B. 从 webarchived_tweet_downloader 导入

[webarchived_tweet_downloader](https://github.com/gfhdhytghd/webarchived_tweet_downloader) 除 Wayback 外还能走**官方 X API**，可以补到 Wayback 没存下来的推文、完整回复链和被回复的原文。先用它抓，再导进来：

```bash
# 1. 用上游工具抓取（在它自己的目录下跑）
python download_archive.py {USERNAME}
#    产出 {USERNAME}_archive/{USERNAME}_archive_assets/{snapshots.json, json/, media/}

# 2. 回到本项目的账号目录，转换格式
python ../../archive.py convert /path/to/{USERNAME}_archive/

# 3. 从 JSON 渲染出伪 wayback HTML
python ../../archive.py render-html

# 4. 补下缺失的媒体，生成索引
python ../../archive.py fetch-media
python ../../archive.py build-index
```

`convert` 会自动在 dump 目录里定位 `snapshots.json`，兼容 `{USER}_archive/{USER}_archive_assets/` 的标准结构和手工整理过的扁平结构。

| 参数 | 说明 |
| --- | --- |
| `--include-unreferenced` | 同时复制未被任何 JSON 引用的孤立媒体（默认跳过，更贴合成品） |

### C. 从 X 官方数据导出包导入（锁推 / 私密账号）

适用于自己账号从 X 申请的完整导出包（含 `data/tweets.js`）：

```bash
python ../../archive.py import-export /path/to/twitter-{USERNAME}-export/
python ../../archive.py render-html
python ../../archive.py fetch-media
python ../../archive.py build-index
```

| 参数 | 说明 |
| --- | --- |
| `--include-deleted` | 同时收录 `deleted-tweets.js`（你主动删过的推文，默认不收） |
| `--no-fill-replied` | 不去 Wayback 补被回复 / 被引用推文的原文（默认会补） |

> `convert` 和 `import-export` 认的是不同格式：前者找 `snapshots.json`，后者找 `data/tweets.js`。传错了脚本会提示你换命令。

---

### 增量更新

直接再次执行相同命令即可，脚本会自动跳过已成功下载的内容，只处理新增和失败的部分：

```bash
python ../../archive.py fetch-cdx {USERNAME}
python ../../archive.py all
```

---

## 子命令详解

| 子命令 | 作用 |
| --- | --- |
| `fetch-cdx` | 调用 Wayback CDX API 抓取快照清单 → `cdx_data.json` |
| `fetch-html` | 下载 Wayback HTML + 抽取 JSON |
| `fetch-media` | 下载所有 JSON 里引用的媒体 |
| `fetch-image` | 只下载图片 |
| `fetch-video` | 只下载视频 |
| `fetch-avatars` | 单独重下头像（修复用） |
| `clean-html` | 清洗 HTML，重写媒体路径为本地引用 |
| `build-index` | 生成 `index.json` |
| `all` | 一把梭：`fetch-html` → `fetch-media` → `clean-html` → `build-index` |
| `convert` | 把 `download_archive.py` 的 dump 转换为本项目格式 |
| `import-export` | 把 X 官方数据导出包转换为本项目格式 |
| `render-html` | 从 JSON 渲染伪 wayback HTML（导入流程用） |
| `retry` | 重试失败项 |
| `dedup` | 媒体去重 + 孤儿清理 |
| `gen-lists` | 生成 `_url_list.txt` / `_list_media.txt` |
| `rebuild-index` | 重建 `_log/archive_index.json`（迁移 / 损坏修复） |

`fetch-html` / `fetch-media` / `fetch-avatars` 支持 `--retry [--file PATH]`，读取失败清单只重跑失败项。`fetch-image` / `fetch-video` 是窄版本，没有 `--retry`，重试请走 `retry --image-failed` / `retry --video-failed`。

---

### `fetch-cdx`

```bash
python archive.py fetch-cdx {USERNAME} [--from YYYYMMDDhhmmss] [--to YYYYMMDDhhmmss] [--collapse-digest] [--force]
```

查询 Wayback Machine CDX API，获取账号所有推文快照的清单，写入 `cdx_data.json`。

| 参数 | 说明 |
| --- | --- |
| `--from YYYYMMDDhhmmss` | 只要这个时间点之后的快照（注意是 14 位完整时间戳） |
| `--to YYYYMMDDhhmmss` | 只要这个时间点之前的快照 |
| `--collapse-digest` | 按 digest 去重，同内容多版本只保留一条（默认**不**去重） |
| `--force` | 覆盖已有 `cdx_data.json` 时不生成 `.bak` 备份 |

---

### `fetch-html`

```bash
python archive.py fetch-html [--workers N] [--delay S] [--force]
```

读取 `cdx_data.json`，逐条下载 Wayback HTML 快照，同时从 HTML 中提取推文原始 JSON 存入 `json/`。

| 参数 | 说明 |
| --- | --- |
| `--workers N` | 并发线程数（默认 7） |
| `--delay S` | 每次请求间隔秒数（默认 0.8） |
| `--force` | 强制重新下载已完成的项 |

---

### `fetch-media` / `fetch-image` / `fetch-video`

```bash
python archive.py fetch-media [--workers N] [--delay S] [--force]
```

扫描 `json/` 下所有推文 JSON，下载引用的图片和视频到 `image/` 和 `video/`，同时下载头像到 `avatar/`。

`fetch-image` 与 `fetch-video` 是只跑其中一类的窄版本，适合分阶段跑或在 CI 里拆 job。

---

### `fetch-avatars`

```bash
python archive.py fetch-avatars [--workers N] [--force] [--retry]
```

单独补全头像下载。扫描所有推文 JSON，对本地缺失的头像重新下载。

---

### `clean-html`

```bash
python archive.py clean-html
python archive.py clean-html --force
```

清洗 HTML，将媒体路径替换为本地路径：

- **头像**：直接由 pid 构造 `../avatar/avatar_{pid}.{ext}`，唯一确定
- **图片**：本地有则用真实文件名，没有则构造预期文件名（以后 retry 下到自动显示）
- **视频**：本地有则替换，没有则删除 video 标签
- **删除** Wayback Machine 工具栏和 JSON 展示元素

已清洗的 HTML 自动跳过，增量跑只处理新增的。

| 参数 | 说明 |
| --- | --- |
| `--force` | 强制重新清洗所有文件 |

---

### `build-index`

```bash
python archive.py build-index
```

扫描 `html/` 和 `json/` 目录，结合本地媒体文件，生成 `index.json` 供前端读取。

每条记录包含：

```json
{
  "file": "20240705_twitter_com_username_status_xxx.html",
  "timestamp": "2024-07-05T14:51:29.000Z",
  "date": "2024-07-05",
  "text": "推文正文预览...",
  "tweet_id": "...",
  "author_name": "...",
  "author_username": "@...",
  "author_avatar": "../avatar/avatar_xxx.jpg",
  "wanted_images": ["../image/xxx.jpg"],
  "wanted_videos": ["../video/xxx.mp4"],
  "wanted_avatars": ["../avatar/avatar_xxx.jpg"],
  "embedded_images": [],
  "embedded_videos": [],
  "is_reply": false,
  "is_virtual": false,
  "is_pinned": false
}
```

同时读取 `profile.json` 的 `pinned` 字段，把对应推文标记为 `is_pinned`。

> `profile.json` 由用户手动维护。**改完置顶后必须重跑 `build-index` 才会生效**——`is_pinned` 是建索引那一刻算出来的快照，不会自动跟着 `profile.json` 变。

---

### `render-html`

```bash
python archive.py render-html [--force]
```

从 `json/` 渲染出结构与 Wayback 快照一致的伪 HTML，供 `clean-html` 与前端使用。`convert` / `import-export` 导入后需要跑这一步，因为那两条路径只有 JSON 没有 HTML。

---

### `retry`（重试失败项）

```bash
python archive.py retry --image-failed
python archive.py retry --image-failed-all
python archive.py retry --video-failed
python archive.py retry --video-failed-all
python archive.py retry --avatar-failed
python archive.py retry --avatar-failed-all
python archive.py retry --media-failed
python archive.py retry --media-failed-all
python archive.py retry --html-failed
python archive.py retry --html-failed-all
```

从对应的 `_log/*.txt` 文件读取失败列表并重新尝试。各选项互斥，一次只能选一个。

| 后缀 | 说明 |
| --- | --- |
| `*-failed` | 可救失败（网络超时、限速等），每次增量自动重试 |
| `*-failed-all` | 永久失败（SSL 错误 = Wayback 未存档、HTTP 4xx），需手动触发 |

---

### `dedup`

```bash
python archive.py dedup [--execute] [--backup] [--delete-orphans]
```

检测重复媒体文件（相同内容不同文件名）和孤儿文件（有文件但无 JSON 引用）。默认 dry-run，加 `--execute` 实际删除。

---

### `gen-lists`

```bash
python archive.py gen-lists
```

生成 `_url_list.txt` / `_list_media.txt`，便于用外部下载器（aria2、IDM 等）批量处理。

---

### `rebuild-index`

```bash
python archive.py rebuild-index
```

从 `_log/*.txt` 和本地媒体文件重建 `archive_index.json` 状态账本。在状态文件损坏或迁移旧版本后使用。

> 注意与 `build-index` 区分：`build-index` 生成前端读取的 `wayback_snapshots/index.json`，`rebuild-index` 修复内部状态账本 `_log/archive_index.json`。

---

## 状态系统

脚本使用 `_log/` 目录追踪每个 URL 的下载状态，支持断点续传和精确重试。

| 状态 | 说明 | 对应文件 |
| --- | --- | --- |
| `done` | 下载成功 | `*_done.txt` |
| `failed` | 可救失败（超时/限速） | `*_failed.txt` |
| `failed_all` | 永久失败（未存档/4xx） | `*_failed_all.txt` |

- **SSL 错误**：Wayback Machine 对未存档资源返回 SSL 握手失败，归为永久失败，不再重试
- **ConnectTimeout**：TCP 连接超时，通常是 Wayback 限速，归为可救失败，下次增量自动重试
- **HTTP 4xx**（除 408/429）：归为永久失败

---

## GitHub Actions 自动化

提供三个 workflow 文件，fork 对应账号的仓库后开箱即用。

> 三个 workflow 都在运行时从外部 URL 拉取 `archive.py`（默认 `https://raw.githubusercontent.com/sjshb57/Test/main/archive.py`，这是给 CI 用的调优副本：更高并发、更短超时）。想换成别的版本，在仓库 Variables 里设 `ARCHIVE_PY_URL` 即可；如果账号仓库根目录自带 `archive.py`，则优先用本地那份。

### `setup.yml` — 首次建档

手动触发（`workflow_dispatch`），串行三个 job：

1. **build-html-image**：`fetch-cdx` → `fetch-html` → `fetch-image` → `clean-html` → `build-index` → 推送（纯文字+图片版，先让 Pages 上线）
2. **build-video**：`fetch-video` → `clean-html --force` → 分批推送（每批约 800MB，规避大 pack 推送 500）
3. **build-avatar**：`fetch-avatars` → `clean-html --force` → `build-index` → 推送（收尾）

收尾阶段可选地派发一次 `update.yml`（`from_setup=true`），需要配置 `DISPATCH_TOKEN` 且 workflow 具备 `actions: write` 权限。

### `update.yml` — 每天自动增量

**每天北京时间 00:00 自动触发**（`cron: '0 16 * * *'`，UTC 16:00 = 北京时间次日 00:00），也可手动触发。
GitHub 的定时任务在高峰期可能延迟几分钟到半小时；仓库连续 60 天无提交时 GitHub 会自动暂停 schedule，提交一次即可恢复。

执行链：

```
fetch-cdx → fetch-html → fetch-image → retry --image-failed → clean-html --force → push
→ fetch-video → retry --video-failed → clean-html --force → push
→ fetch-avatars → retry --avatar-failed → clean-html --force → build-index → push
```

支持两个输入参数：

| 参数 | 说明 |
| --- | --- |
| `from_setup` | 由首次建档链式触发，跑完后自动派发 `retry_all.yml`（需要 `DISPATCH_TOKEN`） |
| `only_index` | 仅重建索引：跳过所有抓取，只跑 `build-index`。改完置顶或资料后用它快速生效，几十秒完成 |

> 想改成别的频率，直接改 `update.yml` 里 `schedule` 的 cron 表达式即可（注意 GitHub 用的是 **UTC**）。

### `retry_all.yml` — 全量重试（手动触发）

专门重试 `failed_all`（永久失败）的媒体文件，适用于 Wayback Machine 补存了之前未存档的内容：

```
retry --image-failed-all / --video-failed-all / --avatar-failed-all
→ clean-html → build-index → push
```

**账号列表来源**：`update.yml` / `retry_all.yml` 优先扫描 `accounts/` 下含 `wayback_snapshots` 的子目录；扫不到才回退用仓库名当用户名（三个 workflow 都还支持可选的 `accounts.txt`，一行一个账号，`#` 开头为注释）。

**并发与推送**：三个 workflow 共用 `concurrency: archive-data` 组，同一时间只会跑一个，避免并发 push 打架；每次 push 前会先 `git pull --no-rebase -X ours`（README/index.html 每次都由 workflow 重新生成，冲突时保留本次结果，不会卡在 rebase 状态把 push 顶掉）。

**超大文件**：单个文件超过 100MB（GitHub 硬限制）会被 `git rm --cached` 移出索引，并自动写入 `.gitignore`，下次 `git add -A` 不会再把它加回来。

---

## 常见问题

**`build-index` 报 `UnboundLocalError: json_data`** — 早期版本的 bug，已修复（`html/` 里有文件但 `json/` 缺对应 JSON 时触发）。升级到最新 `archive.py` 即可。

**Windows 控制台刷一堆 `UnicodeEncodeError: 'gbk' codec`** — 也是早期版本的 bug（日志里的 `✓` / `✗` / `⚠` / `→` 在 GBK 代码页下编码不了）。已修复；旧版本临时绕过可以 `set PYTHONIOENCODING=utf-8`。

**`fetch-cdx` 报 `unrecognized arguments: --no-collapse-digest`** — 该参数从来不存在，正确写法是 `--collapse-digest`（要按 digest 去重才加）。

**Actions 里 `git push` 失败 / 403** — 检查仓库 Settings → Actions → General 的 Workflow permissions 是否给了 `Read and write`；要链式派发别的 workflow，还需要自建 `DISPATCH_TOKEN`（PAT）secret。

**Actions 拉到的 `archive.py` 和仓库里的不一致** — workflow 默认优先用仓库根目录自带的 `archive.py`，没有再拉 `ARCHIVE_PY_URL`（默认 `sjshb57/Test` 的 CI 调优副本）。想固定版本就在 Settings → Variables 里设 `ARCHIVE_PY_URL` 指向自己的 fork/commit。

**Pages 打不开 / 显示 404** — 检查 Settings → Pages 的 Source 是否为 `main` 分支 `/` 根目录；首次建档后 Pages 需要几十秒构建。构建失败时去 Actions 看 `pages build and deployment` 的日志。

**页面白屏但数据是好的** — 多半是 `index.html` 里的账号列表被写坏（例如 `[Bbzv0186, shshu15528]` 少了引号）。正确的应为 `['Bbzv0186','shshu15528']`；重新跑一次 `setup.yml` 或 `update.yml` 会重写这一行。

**定时任务没准时跑** — GitHub 免费版 `schedule` 高峰期会延迟（实测出现过延迟数小时）。着急的话在 Actions 页面手动 `Run workflow`；想提高命中率可以在 `update.yml` 里多加一条 cron（例如 `'0 4 * * *'`）让调度更密集。

---

## 参数调优

修改脚本顶部的常量来调整行为：

```python
# 本地使用（默认）
REQUEST_ATTEMPTS   = 5      # 重试次数
MAX_BACKOFF        = 60.0   # 最大退避等待秒数
MEDIA_TIMEOUT_IMAGE  = (5, 40)   # (connect超时, read超时)
WAYBACK_HTML_TIMEOUT = (5, 60)
DEFAULT_WORKERS_HTML   = 7
DEFAULT_WORKERS_MEDIA  = 8
DEFAULT_WORKERS_AVATAR = 4
DEFAULT_DELAY_HTML     = 0.8
DEFAULT_DELAY_MEDIA    = 0.3

# GitHub Actions 推荐（数据中心网络，IP 每次不同）
REQUEST_ATTEMPTS   = 1
MAX_BACKOFF        = 20.0
MEDIA_TIMEOUT_IMAGE  = (4, 8)
DEFAULT_WORKERS_HTML   = 30
DEFAULT_WORKERS_MEDIA  = 40
DEFAULT_WORKERS_AVATAR = 30
DEFAULT_DELAY_HTML     = 0.15
DEFAULT_DELAY_MEDIA    = 0.08
```

---

## License

Copyright © 2026 sjshb57

本项目基于 [GNU Affero General Public License v3.0](https://www.gnu.org/licenses/agpl-3.0.html) 开源。你可以自由使用、修改和分发本项目，但衍生作品必须同样以 AGPL-3.0 协议开源。

存档内容本身的版权归原作者所有。本工具仅做数字保存，不主张任何内容权利。

---

## 赞助

![赞助图片](https://free.picui.cn/free/2026/06/24/6a3b25866f0fd.jpg)

---

## 本仓库收录的账号

本仓库（`serenmoon/IncandescenceArchiver`）同时作为存档数据仓库使用，每天北京时间 00:00 自动增量：

| 账号 | 存档目录 | 在线浏览 | 数据来源 |
| --- | --- | --- | --- |
| [@Bbzv0186](https://twitter.com/Bbzv0186) | `accounts/Bbzv0186/` | [打开](https://serenmoon.github.io/IncandescenceArchiver/?a=Bbzv0186) | Wayback Machine |
| [@shshu15528](https://twitter.com/shshu15528) | `accounts/shshu15528/` | [打开](https://serenmoon.github.io/IncandescenceArchiver/?a=shshu15528) | Wayback Machine |

**在线浏览总入口**：<https://serenmoon.github.io/IncandescenceArchiver/>

每个账号目录下的结构见上文「目录结构」；`accounts/{USERNAME}/wayback_snapshots/index.json` 是前端读取的索引，`html/` 是清洗后的快照页面。

> 本节由 `setup.yml` 的「生成 README」步骤自动维护。该步骤只会在**没有 README** 或 **README 带自动生成标记**时才重写；本 README 是仓库自带的工具文档、不含该标记，因此后续运行不会覆盖它。
