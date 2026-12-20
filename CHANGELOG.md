# Changelog

## v0.4.5 (2026-12-21)

### English
- **Fixed macOS Update Check SSL Error**: Added `_ssl_context()` in `updater.py` to automatically locate `certifi` or macOS/Linux system CA bundles (`/etc/ssl/cert.pem`, Homebrew OpenSSL `cert.pem`), resolving `CERTIFICATE_VERIFY_FAILED: unable to get local issuer certificate`.
- Includes all features and fixes from `v0.4.4`.

### 中文
- **修复 macOS 在线检查更新 SSL 证书错误**：在 `updater.py` 中新增 `_ssl_context()`，自动优先加载 `certifi` 或 macOS/Linux 系统 CA 根证书（`/etc/ssl/cert.pem`、Homebrew OpenSSL `cert.pem`），解决 `CERTIFICATE_VERIFY_FAILED: unable to get local issuer certificate`。
- 包含 `v0.4.4` 全部功能与修复。

## v0.4.4 (2026-12-21)

### English
- **Clear Paused Task Records**: Added `'PAUSED'` to the finished status set in `task_cleanup.py` and `control.js` so paused task records under Ended Tasks show the **Clear finished records** button and archive safely to `waiting-tasks-history.json` without affecting ingested media or logs.
- Includes all features and performance improvements from `v0.4.3`.

### 中文
- **支持清除已暂停的任务记录**：在 `task_cleanup.py` 和前端 `control.js` 的已结束任务集合中补齐 `'PAUSED'` 状态，「已结束的任务」里现在会正常显示**清除已结束的记录（N）**按钮并安全归档到 `waiting-tasks-history.json`（不影响已入库素材和日志）。
- 包含 `v0.4.3` 全部功能与性能优化。

## v0.4.3 (2026-12-21)

### English
- **Fixed Search Input Freeze**: Stopped rendering tens of thousands of incremental batch `<option>` elements into `#searchScope` (23,540+ in large libraries), eliminating browser focus/reflow freezes.
- **UI Cleanup & Major Speedups**:
  - Removed the redundant search-scope dropdown from the Web UI (API and MCP retain full `scope` compatibility).
  - Cached `manifest.json` summary by `(st_mtime_ns, st_size)` to stop re-parsing a 27 MB file twice per search.
  - Stopped returning 25,000+ batch objects in `state.batches` (> 50 batches), shrinking `/api/state` and `/api/v1-search` payloads from ~3 MB to a few KB.
  - Changed the default Web UI result limit from `5` to **`10`**.
- **Fixed Windows `Install.ps1` Double-BOM Bug**: Stripped duplicate UTF-8 BOM so PowerShell 5.1 parses `param(...)` cleanly.

### 中文
- **修复搜索框严重卡顿**：当库内增量批次超过 50 批（实测 23,540+ 批）时，不再将上万个 `<option>` 塞入 DOM 或全量遍历翻译，点击搜索框恢复瞬时响应。
- **精简界面与大幅提速**：
  - 移除冗余的「搜索范围」下拉框（后端 API 与 MCP 仍保留 `scope` 兼容）。
  - `manifest.json` 摘要按 `(mtime, size)` 缓存，避免每次搜索重复解析 27 MB JSON。
  - `state.batches` 在 > 50 批时不再回传数万条批次对象，接口响应体积从 ~3 MB 降至几 KB。
  - 搜索栏「结果数量」默认值调整为 **10**。
- **修复 Windows `Install.ps1` 双 BOM 问题**：移除源文件开头多余 UTF-8 BOM，避免 PowerShell 5.1 未能解析 `param(...)` 导致创建异常目录名。

## v0.4.2 (2026-12-20)

### English
- **Date/Time Search & Filtering**: Added `date_from`, `date_to`, and `sort` (`relevance`, `date_desc`, `date_asc`) across Web UI, backend API, and MCP (`neil_search` / `neil_catalog`), including date-only browsing without requiring a visual AI model. Responses expose unified `timestamp`, `time_source` (`exif` / `media_metadata` / `mtime` fallback), `captured_at`, and `mtime_ns`.
- **Search Performance**: Added an O(1) preview lookup index (`_previews_by_asset`) and fast epoch-second filtering/sorting with cached local timezone, cutting `date_search(50)` latency by ~3.9x and `filename_search` by ~4.5x on DXP4800.
- **Full-Width Widescreen Layout**: Removed the `1400px` max-width cap on the main/admin workspace so search bars, filters, grids, and basket fill the browser viewport.
- **Auto-Attach Saved L2 Descriptions**: Visual and time-filtered search hits now automatically attach existing saved L2 shot descriptions and tags (preferring overlapping intervals, then nearest midpoint) across Web UI and MCP.

### 中文
- **按时间搜索与筛选**：网页端、后端 API 和 MCP（`neil_search` / `neil_catalog`）新增 `date_from`、`date_to`、`sort`（相关度优先 / 时间最新 / 时间最早），支持留空关键词纯按日期筛选（无需视觉 AI 模型）。统一返回 `timestamp`、`time_source`（预留 `exif` / `media_metadata`，当前存量自动回退 `mtime`）、`captured_at`、`mtime_ns`。
- **检索性能优化**：为预览帧建立 O(1) 哈希索引（`_previews_by_asset`），并在时间过滤/排序中改用浮点秒比较与缓存时区。实测 DXP4800 上 `date_search(50)` 提速约 3.9×、`filename_search` 提速约 4.5×。
- **宽屏铺满布局**：移除主工作区 `1400px` 宽度上限，搜索栏、筛选行、结果网格与已选栏自适应铺满浏览器宽度。
- **自动挂载已有 L2 画面描述**：SigLIP 视觉搜索、纯时间筛选等结果自动关联并显示已保存的 L2 画面描述与镜头标签（视频优先匹配重叠时间窗，无重叠则取最近镜头），MCP 搜索同步返回 `description` / `description_tags`。

## v0.4.1 (2026-12-12)

### English
- **Crash-Safe L2 Resume**: Added automatic recovery for interrupted `analysis-l2` (AI shot description) jobs after unexpected restarts or power loss. Stale `running.lock` files no longer block search or UI actions, and interrupted library-wide L2 jobs are automatically placed into the **Tasks** queue as `REVIEW_REQUIRED` for one-click **Resume**.
- **Cross-Platform Auto-Updater**: Added built-in version checking (`latest.json`) and SHA256-verified one-click in-place upgrades for Windows (`windows-x64`) and macOS (`macos-arm64`), plus version status reporting on NAS Docker deployments.
- **Public Release Channel**: Configured default update feed against `youngfilmliuyao-lang/neil-media-library` Releases with configurable custom feed URL support.

### 中文
- **AI 镜头描述（L2）断点自动恢复**：新增意外重启/断电后的死锁自动清理与任务队列恢复机制。容器或服务重启后不再锁死搜索和界面，被中断的全库 L2 分析任务会自动进入“任务”列表（待确认状态），支持一键**继续**接着跑。
- **全平台在线升级功能**：新增版本检查（`latest.json`）与基于 SHA256 校验的一键升级能力，Windows 与 macOS 支持升级后自动重启并完整保留本地数据；NAS 端支持版本检测与更新提示。
- **公开版本发布通道**：默认对接 `youngfilmliuyao-lang/neil-media-library` 公开 Release，同时支持在界面中自定义内网或镜像更新源地址。
