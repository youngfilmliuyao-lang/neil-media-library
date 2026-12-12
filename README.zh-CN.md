# Neil 影视素材库（Neil MediaHub）

[English](./README.md) · [版本下载 (Releases)](https://github.com/youngfilmliuyao-lang/neil-media-library/releases) · [更新日志](./CHANGELOG.md)

**Neil MediaHub** 是一款面向剪辑师与后期工作室的**本地优先 AI 影视素材库管理与交付工具**。它在保证原始素材始终**只读安全**的前提下，提供视觉与语义检索、AI 镜头级画面描述、DaVinci Resolve 剪辑交接，以及 **Windows / macOS / NAS (Docker)** 跨平台协同。

> **仓库说明**：本公开仓库用于发布中英文使用说明与官方成品安装包（Releases），源代码保留在私有开发仓库中。

---

## 核心特性

- **原始素材始终只读**：绝不移动、篡改或删除本机或 NAS 上的原始拍摄素材。
- **本地与分布式 AI 检索**：
  - 支持 **SigLIP** 视觉/文本跨模态搜索，以及 **BGE-M3 + Qwen-VL** 镜头级描述分析（L0 / L1 / L2）。
  - 素材入库或 AI 分析进行期间，仍支持并发只读搜索。
- **断电/重启安全恢复（断点续跑）**：
  - 已完成的镜头描述与文本向量实时落盘保存，重新提交或恢复时自动跳过复用。
  - 若 NAS 或电脑在 L2 画面描述过程中意外重启，系统开机时会自动清理残留锁文件并解除搜索锁定，同时将被中断的任务放入**“任务”**列表，支持**一键继续**。
- **DaVinci Resolve 剪辑交接**：
  - 搜索选片后一键复制到工程目录并支持跨平台迁移（便携索引快照、备份校验与恢复）。
- **内置应用内自动升级**：
  - 启动后自动检测本仓库 GitHub Releases（也可在右上角点击版本号手动检查），支持 **SHA256 校验后一键原地升级**，升级过程不触碰任何素材库数据与配置。

---

## 支持平台与安装

前往 [GitHub Releases 最新版本](https://github.com/youngfilmliuyao-lang/neil-media-library/releases/latest) 下载对应平台安装包：

| 平台 | 安装包 | 说明 |
| :--- | :--- | :--- |
| **Windows (x64)** | `NeilMediaLibrary-<version>-windows-x64.zip` | 免配置便携/安装版（内置 Python 与 NumPy），解压即可运行；用户数据独立保存在 `%LOCALAPPDATA%\NeilMediaLibrary`。 |
| **macOS (Apple Silicon / arm64)** | `NeilMediaLibrary-<version>-macos-arm64.zip` | 解压后将 `NeilMediaLibrary.app` 拖入 `/Applications`（支持 macOS 15+）。 |
| **NAS (Docker x86_64)** | Docker Compose 部署 | 在 NAS 局域网提供 Web 服务与 CPU 搜索，桌面端可作为分布式 GPU 算力节点协作分析。 |

---

## 应用内在线升级说明

1. 打开网页端后，系统会自动检查更新；你也可以随时点击右上角的**版本号按钮**（如 `v0.4.1`）打开更新面板。
2. 如有新版本，查看中/英文更新日志后点击 **“立即升级”**：
   - **Windows / macOS**：自动下载对应安装包并校验 SHA256，安全退出当前服务后替换程序文件，**完整保留全部本地素材库与设置**，随后自动重启新版。
   - **NAS (Docker)**：由于 NAS 容器启用了只读沙箱保护（`read_only: true`），面板会提示最新版本信息并在确认后指引在 NAS 宿主机更新镜像。
3. **自定义更新源（可选）**：如内网或特殊网络环境需要镜像加速，可在更新面板中修改 `latest.json` 地址并保存。

---

## 安全与隐私设计

- **无遥测上报**：检查更新仅请求公开的静态 `latest.json` 清单。
- **SHA256 强校验**：所有更新包在解压覆盖前均强制比对 SHA256 哈希值，不一致立即中止。
- **程序与数据分离**：升级仅覆盖程序目录，绝不修改任何视频素材、向量索引、备份或管理员密钥。
