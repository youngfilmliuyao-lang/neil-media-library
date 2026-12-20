# Neil 影视素材库（Neil MediaHub）

[English](./README.md) · [版本下载 (Releases)](https://github.com/youngfilmliuyao-lang/neil-media-library/releases) · [更新日志](./CHANGELOG.md)

**Neil MediaHub** 是一款面向剪辑师与后期工作室的**本地优先 AI 影视素材库管理与交付工具**。它在保证原始素材始终**只读安全**的前提下，提供视觉/语义与**按日期时间检索**、AI 镜头级画面描述、DaVinci Resolve 剪辑交接、MCP 工具集成，以及 **Windows / macOS / Linux NAS (Docker)** 跨平台协同。

> **仓库说明**：本公开仓库用于发布中英文使用说明与官方成品安装包（Releases），源代码保留在私有开发仓库中。

---

## 核心特性

- **原始素材始终只读**：绝不移动、篡改或删除本机或 NAS 上的原始拍摄素材。
- **视觉 + 语义 + 时间联合检索**：
  - 支持 **SigLIP** 跨模态以文搜画、**BGE-M3 + Qwen-VL** 镜头级描述分析（L0 / L1 / L2）。
  - 支持按 **开始日期 / 结束日期** 筛选与排序（`相关度优先` / `时间最新` / `时间最早`）；**可留空关键词纯按日期筛选**（无需视觉 AI 模型）。
  - 搜索结果自动挂载已有 L2 画面描述与镜头标签（视频优先匹配时间窗重叠最大的镜头）。
- **分布式算力池协同**：
  - Linux / NAS 容器适合常驻提供网页检索、任务队列和只读挂载；**视频/图片抽帧、向量编码和 L2 画面描述强烈推荐交给 Windows（CUDA）或 macOS（Apple Silicon MPS）工作站作为算力节点协作完成**。
- **断电/重启安全恢复（断点续跑）**：
  - 已完成的镜头描述与文本向量实时落盘保存，中断重启后自动清理残留锁并放入**“任务”**列表支持**一键继续**。
- **DaVinci Resolve 交接与 MCP 集成**：
  - 选片后一键复制到工程目录并校验 SHA256；内置 stdio MCP（`neil_mcp.py`），支持按语义、文件名、日期时间检索并联动 Resolve。
- **内置应用内自动升级**：
  - 启动后自动检测 GitHub Releases（`latest.json`），支持 **SHA256 校验后一键原地升级**，升级过程不触碰任何素材库数据与配置。

---

## 部署指南

### 1. Windows（x64）与 macOS（Apple Silicon）

前往 [GitHub Releases 最新版本](https://github.com/youngfilmliuyao-lang/neil-media-library/releases/latest) 下载：

| 平台 | 安装包 | 说明 |
| :--- | :--- | :--- |
| **Windows (x64)** | `NeilMediaLibrary-<version>-windows-x64.zip` | 内置 Python 与 NumPy，解压后运行 `Install.ps1`（支持 `-InstallRoot` 指定安装盘符，如 `D:\NeilMediaLibrary`）；用户数据独立保存在 `%LOCALAPPDATA%\NeilMediaLibrary`。 |
| **macOS (arm64)** | `NeilMediaLibrary-<version>-macos-arm64.zip` | 解压后将 `NeilMediaLibrary.app` 拖入 `/Applications`（支持 macOS 15+）。 |

### 2. Linux / NAS 容器版（Docker Compose）

适合在绿联 DXP4800、群晖、飞牛等 x86_64 Linux NAS 上 24 小时常驻运行：

1. 将包含 `docker/` 的部署目录放到 NAS 上，进入 `docker/` 目录：
   - 复制 `.env.example` 为 `.env`，填写：
     - `NEIL_LAN_HOSTS`：NAS 的局域网 IP / 主机名（或 Tailscale 地址）
     - `NEIL_DATA`：素材库数据持久化目录（索引、缩略图、设置、任务记录）
     - `NEIL_MEDIA`：原始素材目录（容器内**只读挂载** `:ro`）
   - 复制 `admin_key.example` 为 `admin_key.txt`，填入 10～128 位管理员密钥。这两个文件不要提交到 git。
   - **时区建议**：在 `compose.yaml` 的 `environment` 中建议添加 `TZ: Asia/Shanghai`（或你所在的时区），确保按日期筛选时与本地拍摄日期边界一致。
2. 启动基础容器（无视觉 AI，可浏览、按文件名和**按日期时间筛选**）：
   ```bash
   docker compose up -d --build
   ```
3. **（可选）叠加 CPU 文字搜画面 AI 镜像**：
   ```bash
   # 1) 下载固定版本 SigLIP 模型（约 1.5 GB，支持断点续传与 SHA-256 校验）
   python3 scripts/nas_ai_setup.py /volume2/docker/<部署目录>/runtime

   # 2) 在 .env 中添加：NEIL_AI_RUNTIME=/volume2/docker/<部署目录>/runtime
   #    内存默认 4g，可用 NEIL_AI_MEMORY 调整

   # 3) 先构建基础镜像，再叠加 AI 镜像并启动
   docker compose -f compose.yaml build
   docker compose -f compose.yaml -f compose.ai.yaml up -d --build
   ```
   > 如有 Intel 核显 VAAPI 硬解配置文件 `compose.vaapi.yaml`，启动时一并附加：
   > `docker compose -f compose.yaml -f compose.ai.yaml -f compose.vaapi.yaml up -d --build`
4. 打开浏览器访问 `http://<NAS 地址>:8765`，使用管理员密钥登录。

---

## 性能不足？推荐使用分布式算力池

Linux / NAS 容器默认仅使用 CPU 运行，**不适合直接执行大规模视频抽帧、向量编码或 L2 大模型画面描述**。如果你遇到以下情况：
- 新入库素材多、NAS CPU 长时间占满；
- 需要对素材做 Qwen-VL / BGE-M3 镜头级画面描述（L2）；
- 希望缩短分析耗时；

**推荐架构：NAS 常驻管理 + 桌面 GPU 算力节点协作**
1. **NAS 端（主控节点）**：在网页端 **设置 → 分布式算力池** 中开启算力池，并生成一次性配对码。
2. **桌面端（算力节点）**：在性能更强的 **Windows（NVIDIA CUDA）** 或 **macOS（Apple Silicon MPS）** 机器上打开 Neil MediaHub，填入 NAS 地址和配对码完成配对。
3. 配对完成后，新入库分析与批量 L2 画面描述任务会自动分发到在线桌面节点执行，结果回传并落盘在 NAS 中；**NAS 端继续保持低负载并发搜索与网页浏览**。

### 大规模素材库（2 万+ 条素材）性能参考
- **首次启动**：容器需要加载并校验向量索引，2.5 万条素材约需 **2–3 分钟**（期间显示 `health: starting`，完成后输出 `NAS_READY` / `SEARCH_READY`）。
- **检索响应**：文件名搜索与目录列表约几十毫秒；纯日期筛选约 **0.5 秒**；CPU SigLIP 语义搜索约 **1–2 秒**（`v0.4.3+` 已内置 O(1) 预览索引、`manifest.json` 摘要缓存与批次下拉框精简）。
- **内存建议**：基础容器默认 2 GB；开启 AI 镜像（`compose.ai.yaml`）建议 **4 GB 及以上**。

---

## 应用内在线升级说明

1. 打开网页端后，系统会自动检查更新；你也可以点击右上角的**版本号按钮**（如 `v0.4.4`）打开更新面板。
2. 如有新版本，查看中/英文更新日志后点击 **“立即升级”**：
   - **Windows / macOS**：自动下载对应安装包并校验 SHA256，安全退出当前服务后仅替换程序文件，**完整保留全部本地素材库与设置**，随后自动重启新版。
   - **NAS (Docker)**：由于容器启用了只读沙箱保护（`read_only: true`），面板会提示最新版本信息，请在 NAS 宿主机更新源码并执行 `docker compose ... up -d --build` 完成升级（`/data` 数据卷完整保留）。
3. **自定义更新源（可选）**：如内网或特殊网络环境需要镜像加速，可在更新面板中修改 `latest.json` 地址并保存。

---

## 安全与隐私设计

- **只读与最小权限**：NAS 容器默认 `:ro` 只读挂载素材目录、`read_only: true` 根文件系统、普通用户运行并移除全部特权（`cap_drop: [ALL]`）。
- **无遥测上报**：检查更新仅请求公开的静态 `latest.json` 清单。
- **SHA256 强校验**：所有更新包在解压覆盖前均强制比对 SHA256 哈希值，不一致立即中止。
- **程序与数据分离**：升级仅覆盖程序目录，绝不修改任何视频素材、向量索引、备份或管理员密钥。
