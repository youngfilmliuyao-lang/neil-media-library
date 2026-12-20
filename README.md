# Neil MediaHub (`neil-media-library`)

[简体中文](./README.zh-CN.md) · [Releases](https://github.com/youngfilmliuyao-lang/neil-media-library/releases) · [Changelog](./CHANGELOG.md)

**Neil MediaHub** is a local-first AI media asset library and post-production workflow tool designed for video editors and studios. It keeps all original camera footage read-only while providing visual, semantic, and **date/time search**, shot-level AI descriptions, DaVinci Resolve handoff, MCP tool integration, and cross-platform collaboration across **Windows**, **macOS**, and **Linux NAS (Docker)**.

> **Repository Note**: This public repository hosts bilingual documentation and official release packages (`Releases`). Source code is maintained privately.

---

## Key Features

- **Read-Only Original Media**: Never moves, modifies, or deletes source footage on local drives or NAS shares.
- **Visual + Semantic + Date/Time Search**:
  - Supports **SigLIP** cross-modal text-to-image search and **BGE-M3 + Qwen-VL** shot-level descriptions (L0 / L1 / L2).
  - Filter by **start / end date** and sort by relevance or time (`date_desc` / `date_asc`). **Date-only browsing works without a visual AI model.**
  - Search results automatically attach existing saved L2 shot descriptions and tags (preferring overlapping intervals for videos).
- **Distributed Compute Pool**:
  - Run the lightweight Linux/NAS container 24/7 for web browsing, search, and read-only media mounts, while offloading heavy video/image analysis and L2 shot descriptions to **Windows (CUDA)** or **macOS (Apple Silicon MPS)** workstation workers.
- **Crash-Safe L2 Resume & Task Queue**:
  - Completed shot descriptions and vector embeddings are persisted incrementally. Stale locks are cleared automatically on restart, placing interrupted jobs back into **Tasks** for one-click **Resume**.
- **DaVinci Resolve Handoff & MCP Integration**:
  - Copy SHA256-verified subsets into project folders for editing. Built-in stdio MCP server (`neil_mcp.py`) supports semantic, filename, and date/time queries.
- **Built-In In-App Auto-Updater**:
  - Automatically checks GitHub Releases (`latest.json`) and supports one-click **SHA256-verified** in-place upgrades on Windows and macOS without touching user data.

---

## Deployment Guide

### 1. Windows (x64) & macOS (Apple Silicon)

Download the latest archive from [GitHub Releases](https://github.com/youngfilmliuyao-lang/neil-media-library/releases/latest):

| Platform | Package | Notes |
| :--- | :--- | :--- |
| **Windows (x64)** | `NeilMediaLibrary-<version>-windows-x64.zip` | Self-contained (embedded Python + NumPy). Run `Install.ps1` (supports `-InstallRoot`, e.g. `D:\NeilMediaLibrary`). User data lives separately in `%LOCALAPPDATA%\NeilMediaLibrary`. |
| **macOS (arm64)** | `NeilMediaLibrary-<version>-macos-arm64.zip` | Extract and drag `NeilMediaLibrary.app` into `/Applications` (macOS 15+). |

### 2. Linux / NAS Container (Docker Compose)

Recommended for always-on x86_64 Linux NAS hosts (e.g., Ugreen DXP4800, Synology, fnOS):

1. Place your deployment folder containing `docker/` on the NAS and enter `docker/`:
   - Copy `.env.example` to `.env` and set:
     - `NEIL_LAN_HOSTS`: NAS LAN IP / hostname (or Tailscale address)
     - `NEIL_DATA`: persistent library data folder (indexes, previews, settings, task history)
     - `NEIL_MEDIA`: source media folder (mounted **read-only** `:ro` inside the container)
   - Copy `admin_key.example` to `admin_key.txt` and write a 10–128 character admin key. Do not commit either file to git.
   - **Timezone tip**: Add `TZ: Asia/Shanghai` (or your local timezone) under `environment` in `compose.yaml` so date-range filters align with local shooting dates.
2. Start the base container (browsing, filename search, and **date/time search** without visual AI):
   ```bash
   docker compose up -d --build
   ```
3. **(Optional) Enable CPU Text-to-Visual Search (AI Add-On Image)**:
   ```bash
   # 1) Download pinned SigLIP model (~1.5 GB, resumable, SHA-256 verified)
   python3 scripts/nas_ai_setup.py /volume2/docker/<deploy-dir>/runtime

   # 2) Add to .env: NEIL_AI_RUNTIME=/volume2/docker/<deploy-dir>/runtime
   #    Default memory limit is 4g (adjustable via NEIL_AI_MEMORY)

   # 3) Build the base image first, then layer the AI add-on and start
   docker compose -f compose.yaml build
   docker compose -f compose.yaml -f compose.ai.yaml up -d --build
   ```
   > If you also use Intel VAAPI (`compose.vaapi.yaml`), append `-f compose.vaapi.yaml` to the `up` command.
4. Open `http://<NAS-address>:8765` in a browser and sign in with your admin key.

---

## Low NAS Performance? Use the Distributed Compute Pool

The Linux/NAS container runs on CPU by default and is **not intended for heavy video decoding, batch embedding, or local L2 VLM shot descriptions**. When you have large ingest batches or want fast Qwen-VL / BGE-M3 descriptions:

**Recommended setup: Always-on NAS + Workstation GPU Workers**
1. **On the NAS (coordinator)**: Open **Settings → Distributed Compute Pool**, enable the pool, and generate a one-time pairing code.
2. **On a Windows (NVIDIA CUDA) or macOS (Apple Silicon MPS) workstation**: Open Neil MediaHub, enter the NAS address and pairing code to join as a worker.
3. Heavy ingest analysis and batch L2 shot descriptions are automatically leased to online desktop workers and persisted back to the NAS, keeping the NAS responsive for web browsing and search.

### Large Library Expectations (20,000+ Assets)
- **Cold startup**: Loading and verifying indexes for ~25,000 assets takes roughly **2–3 minutes** on a NAS (`health: starting` until `NAS_READY` / `SEARCH_READY` appear in logs).
- **Search latency**: Filename & catalog lookups take tens of milliseconds; pure date filtering takes ~**0.5 s**; CPU SigLIP semantic search takes ~**1–2 s** (`v0.4.3+` includes O(1) preview indexing, `manifest.json` summary caching, and trimmed `state.batches` payloads).
- **Memory**: 2 GB default for the base image; **4 GB+** recommended with `compose.ai.yaml`.

---

## In-App Upgrade Guide

1. Open the web UI and click the **version pill** (e.g. `v0.4.4`) in the top-right header, or let auto-check notify you when a new version is published.
2. Review the changelog and click **Upgrade Now**:
   - **Windows / macOS**: Downloads the platform archive, verifies its SHA256 checksum, replaces only application files, preserves all libraries and settings, and restarts automatically.
   - **NAS (Docker)**: Because the container runs with `read_only: true`, update the deployment files on the NAS host and re-run `docker compose ... up -d --build` (the `/data` volume is preserved).
3. Optional: Customize the **Update Feed URL** inside the update dialog (e.g. to point at an internal LAN mirror `latest.json`).

---

## Privacy & Security

- **Read-only & least privilege**: NAS container mounts media `:ro`, uses a read-only root filesystem, runs as a non-root user, and drops all Linux capabilities (`cap_drop: [ALL]`).
- **No telemetry**: Update checks fetch only a static `latest.json` manifest.
- **Checksum verification**: Every downloaded update archive is verified against its published `SHA256SUMS.txt` / `latest.json` SHA256 digest before extraction.
- **Data isolation**: User libraries, search indexes, and AI profiles reside outside the application directory and are never overwritten during upgrades.
