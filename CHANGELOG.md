# Changelog

## v0.4.1 (2026-12-12)

### English
- **Crash-Safe L2 Resume**: Added automatic recovery for interrupted `analysis-l2` (AI shot description) jobs after unexpected restarts or power loss. Stale `running.lock` files no longer block search or UI actions, and interrupted library-wide L2 jobs are automatically placed into the **Tasks** queue as `REVIEW_REQUIRED` for one-click **Resume**.
- **Cross-Platform Auto-Updater**: Added built-in version checking (`latest.json`) and SHA256-verified one-click in-place upgrades for Windows (`windows-x64`) and macOS (`macos-arm64`), plus version status reporting on NAS Docker deployments.
- **Public Release Channel**: Configured default update feed against `youngfilmliuyao-lang/neil-media-library` Releases with configurable custom feed URL support.

### 中文
- **AI 镜头描述（L2）断点自动恢复**：新增意外重启/断电后的死锁自动清理与任务队列恢复机制。容器或服务重启后不再锁死搜索和界面，被中断的全库 L2 分析任务会自动进入“任务”列表（待确认状态），支持一键**继续**接着跑。
- **全平台在线升级功能**：新增版本检查（`latest.json`）与基于 SHA256 校验的一键升级能力，Windows 与 macOS 支持升级后自动重启并完整保留本地数据；NAS 端支持版本检测与更新提示。
- **公开版本发布通道**：默认对接 `youngfilmliuyao-lang/neil-media-library` 公开 Release，同时支持在界面中自定义内网或镜像更新源地址。
