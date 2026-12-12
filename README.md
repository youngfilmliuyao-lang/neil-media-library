# Neil MediaHub (`neil-media-library`)

[简体中文](./README.zh-CN.md) · [Releases](https://github.com/youngfilmliuyao-lang/neil-media-library/releases) · [Changelog](./CHANGELOG.md)

**Neil MediaHub** is a local-first AI media asset library and post-production workflow tool designed for video editors and studios. It keeps all original camera footage read-only while providing fast visual/semantic search, shot-level AI descriptions, DaVinci Resolve handoff, and seamless cross-platform collaboration across **Windows**, **macOS**, and **NAS (Docker)**.

> **Repository Note**: This public repository hosts bilingual documentation and official release packages (`Releases`). Source code is maintained privately.

---

## Key Features

- **Read-Only Original Media**: Never moves, modifies, or deletes your source footage on local drives or NAS shares.
- **Local & Distributed AI Search**:
  - Supports **SigLIP** visual/text embedding search and **BGE-M3** + **Qwen-VL** shot-level descriptions (L0/L1/L2).
  - Read-only search stays responsive even while ingest or L2 analysis tasks are running.
- **Crash-Safe L2 Resume & Task Queue**:
  - Completed shot descriptions and vector embeddings are persisted incrementally.
  - If a server or NAS reboots mid-analysis, stale analysis locks are automatically cleared on startup and the interrupted job appears in the **Tasks** queue for one-click **Resume**.
- **DaVinci Resolve Handoff**:
  - Pick matching clips in the web UI and copy verified subsets into project folders for editing, or share across Windows / macOS / NAS via portable library snapshots & backups.
- **Built-In In-App Auto-Updater**:
  - Automatically checks GitHub Releases (`latest.json`) and supports one-click **SHA256-verified** in-place upgrades on Windows and macOS (preserving all local libraries, databases, and settings).

---

## Supported Platforms & Installation

Download the latest archive for your platform from [GitHub Releases](https://github.com/youngfilmliuyao-lang/neil-media-library/releases/latest):

| Platform | Package | Notes |
| :--- | :--- | :--- |
| **Windows (x64)** | `NeilMediaLibrary-<version>-windows-x64.zip` | Self-contained portable/installed edition (includes embedded Python + NumPy). Extract and run the launcher; user data is stored separately in `%LOCALAPPDATA%\NeilMediaLibrary`. |
| **macOS (Apple Silicon / arm64)** | `NeilMediaLibrary-<version>-macos-arm64.zip` | Extract and drag `NeilMediaLibrary.app` into `/Applications`. Supports macOS 15+. |
| **NAS (Docker x86_64)** | Deployed via Docker Compose | Runs headless LAN web UI + CPU SigLIP search; desktop workstations can act as distributed GPU workers. |

---

## In-App Upgrade Guide

1. Open the Neil MediaHub web interface and click the **version pill** (e.g. `v0.4.1`) in the top-right header, or let auto-check notify you when a new version is published.
2. Review the release notes and click **Upgrade Now**:
   - **Windows / macOS**: Downloads the platform archive, verifies its SHA256 checksum, replaces only application binaries, preserves all media libraries and settings, and restarts automatically.
   - **NAS (Docker)**: Because the NAS container runs with a read-only root filesystem (`read_only: true`), use the update dialog to check version availability and apply the image update on your NAS host.
3. Optional: In the update dialog, you can customize the **Update Feed URL** (for example, pointing to an internal LAN mirror `latest.json`).

---

## Privacy & Security

- **No telemetry**: Update checks fetch only a static `latest.json` manifest.
- **Checksum verification**: Every downloaded update archive is verified against its published `SHA256SUMS.txt` / `latest.json` SHA256 digest before extraction.
- **Data isolation**: User libraries, search indexes, and AI profiles reside outside the application directory and are never overwritten during upgrades.
