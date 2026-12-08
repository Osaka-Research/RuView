# π RuView

**Turn commodity WiFi signals into contactless presence detection, vital-sign monitoring, and spatial intelligence — zero cameras, zero wearables, 100% local.**

[![Rust 1.85+](https://img.shields.io/badge/rust-1.85%2B-orange.svg)](https://www.rust-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Docker: multi-arch](https://img.shields.io/badge/docker-amd64%20%2B%20arm64-blue.svg)](https://hub.docker.com/r/ruvnet/wifi-densepose)
[![PyPI: ruview](https://img.shields.io/pypi/v/ruview?label=pypi%20ruview)](https://pypi.org/project/ruview/)
[![crates.io](https://img.shields.io/crates/v/wifi-densepose-ruvector.svg)](https://crates.io/crates/wifi-densepose-ruvector)

<p align="center">
  <a href="https://ruvnet.github.io/RuView/">
    <img src="assets/ruview-hero-h3-v3.gif" alt="RuView WiFi DensePose — real-time pose, breathing, and heart-rate visualization from WiFi CSI" width="100%">
  </a>
</p>

[Quick Start](#quick-start) · [How It Works](#how-it-works) · [Features](#features) · [Model Reality Check](#model-reality-check) · [Configuration](#configuration) · [Live Demos](https://ruvnet.github.io/RuView/)

---

## Why RuView

Cameras fail in the dark, stop at walls, and create GDPR/HIPAA video-retention liabilities. Dedicated PIR or mmWave sensors require new wiring in every room. RuView reads Channel State Information (CSI) perturbations from commodity WiFi frames using ~$9 ESP32-S3/C6 nodes (or host RSSI for coarse motion) and runs a Rust signal-processing and inference server locally with no cloud dependency.

| Capability | RuView (ESP32-S3/C6 CSI) | Camera Systems | PIR / Standalone Radar |
|---|---|---|---|
| **Privacy** | No video or optical PII; optional `--privacy-mode` strips biometrics | Captures identifiable video; requires signage/retention | No video, limited multi-person semantics |
| **Through-wall & darkness** | Works in total darkness and through walls (~5 m, signal-dependent) | Line-of-sight only; needs visible or IR illumination | PIR blocked by walls/glass; radar short-range |
| **Outputs** | Presence, multi-person count, motion, breathing/HR estimates, falls | Full vision & pose | Binary motion (PIR) or range/Doppler |
| **Hardware cost per zone** | ~$9/node (ESP32-S3/C6) or $0 RSSI-only fallback | $200–$2,000+ | $15–$150 + dedicated wiring |
| **Smart home integration** | Native Home Assistant MQTT (21 entities/node), Apple Home HAP, Matter | Cloud/NVR bridges | Hub-dependent |

> **Research & Beta Notice:** RuView is beta software for research and prototyping — **not** a medical device or life-safety system. Vital-sign and pose outputs require independent validation before any operational use.

---

## Features

- **Contactless presence & zone occupancy:** Combines a trained presence head with a phase-variance fallback (`< 1 ms` frame processing, ~30 s ambient calibration) and adaptive P95 multi-person counting across zones (`/api/v1/zones`).
- **Vital-sign & fall heuristics:** Bandpass filtering on wrapped CSI phase estimates breathing rate (`0.1–0.5 Hz`, `6–30 BPM`) and heart rate (`0.8–2.0 Hz`, `40–120 BPM`), alongside a phase-acceleration fall detector with 3-frame debounce and 5 s cooldown.
- **Tiny on-device CSI embeddings:** Self-supervised contrastive encoder ([`ruvnet/wifi-densepose-pretrained`](https://huggingface.co/ruvnet/wifi-densepose-pretrained)) produces 128-dim room fingerprints (`82.3%` held-out temporal-triplet accuracy; 4-bit quantized bundle fits in `8 KB`) with per-room MicroLoRA adaptation.
- **Native smart-home bridges:** Ships a Home Assistant MQTT auto-discovery publisher (`--mqtt`, 21 entities per node + 3 starter blueprints), an Apple Home HAP-1.1 bridge (`homecore-server`), and a Matter bridge (`cog-ha-matter`).
- **Python & Rust SDKs + AI agent tooling:** Use the compiled PyO3 wheel (`pip install ruview` or `pip install wifi-densepose`), embed individual `wifi-densepose-*` Rust crates, or connect Claude Code / Codex / MCP clients via [`@ruvnet/ruview`](harness/ruview/README.md) and [`@ruvnet/rvagent`](tools/ruview-mcp/README.md).
- **Fail-closed security & deterministic proof:** Refuses routable unauthenticated HTTP binds unless `RUVIEW_API_TOKEN` is set, gates inbound UDP CSI with `RUVIEW_UDP_ALLOW`, and includes a one-command SHA-256 deterministic signal-pipeline check (`./verify`).

<p align="center">
  <a href="https://ruvnet.github.io/RuView/">
    <img src="assets/v2-screen.png" alt="RuView Web UI — live sensing observatory and setup view" width="800">
  </a>
  <br>
  <a href="https://ruvnet.github.io/RuView/"><strong>▶ Live Observatory Demo</strong></a> ·
  <a href="https://ruvnet.github.io/RuView/pose-fusion.html"><strong>▶ Dual-Modal Pose Fusion</strong></a> ·
  <a href="https://ruvnet.github.io/RuView/pointcloud/"><strong>▶ 3D Point Cloud</strong></a> ·
  <a href="https://ruvnet.github.io/RuView/three.js/"><strong>▶ three.js Gallery (5)</strong></a>
</p>

---

## Quick Start

### Option A: Docker (Evaluates in 30 seconds, no hardware required)

The Docker image defaults `CSI_SOURCE=auto` (which exits `78` if no ESP32/WiFi hardware is present) and requires `RUVIEW_API_TOKEN` for non-loopback binds (exits `64` without it). Run in explicit simulated mode for instant local evaluation:

```bash
# 1. Generate a local API token and start the Rust sensing server + UI
export RUVIEW_API_TOKEN=$(openssl rand -hex 32)
docker run --rm -d --name ruview \
  -p 127.0.0.1:3000:3000 -p 127.0.0.1:3001:3001 \
  -e RUVIEW_API_TOKEN -e CSI_SOURCE=simulated \
  ruvnet/wifi-densepose:latest

# 2. Verify health & read the latest sensing snapshot
curl -s http://127.0.0.1:3000/health
curl -s -H "Authorization: Bearer $RUVIEW_API_TOKEN" http://127.0.0.1:3000/api/v1/sensing/latest

# 3. Open the UI at http://127.0.0.1:3000 (stop later with: docker stop ruview)
```

> **Receiving real ESP32 frames in Docker:** Add `-p 5005:5005/udp`, `-e CSI_SOURCE=esp32`, and `-e RUVIEW_UDP_ALLOW=<node-ip-or-cidr>` (on Docker Desktop for macOS/Windows, see [docs/user-guide.md](docs/user-guide.md)).

### Option B: Build & Run from Source (Rust)

```bash
# 1. Clone and build the v2 Rust workspace
git clone https://github.com/Osaka-Research/RuView.git
cd RuView/v2
cargo build --release -p wifi-densepose-sensing-server

# 2. Start the server (defaults: HTTP :8080, WS :8765, UDP :5005, bind 127.0.0.1)
./target/release/sensing-server --source simulated --ui-path ../ui

# 3. Verify tests or deterministic signal proof
cargo test --workspace --no-default-features
```

### Option C: Python Wheel (`ruview` / `wifi-densepose`)

```bash
pip install "ruview[client]"   # or: pip install "wifi-densepose[client]"
```

```python
from ruview import BreathingExtractor, HeartRateExtractor

br = BreathingExtractor.esp32_default()  # 56 subcarriers @ 100 Hz
hr = HeartRateExtractor.esp32_default()
```

### Deterministic Pipeline Verification (No Hardware)

Confirm the signal-processing chain produces bit-exact output against the published SHA-256 reference:

```bash
./verify                 # Runs archive/v1/data/proof/verify.py (expects VERDICT: PASS)
```

---

## How It Works

```mermaid
flowchart LR
    R["WiFi AP / Router"] -->|"RF scattering"| E["ESP32-S3 / C6 Node<br/>(56 subcarriers, ADR-018)"]
    E -->|"UDP :5005"| S["Rust Sensing Server<br/>(wifi-densepose-sensing-server)"]
    S --> DSP["DSP & Coherence Gate<br/>(Hampel, SpotFi, Bandpass, FFT)"]
    DSP --> ML["Inference & Embeddings<br/>(Vitals, Presence, RVF / Candle)"]
    ML --> REST["REST API (:8080 / :3000)<br/>& Web UI"]
    ML --> WS["WebSocket Stream<br/>(:8765 / :3001 /ws/sensing)"]
    ML --> SH["Smart Home & Agents<br/>(MQTT HA-DISCO, HAP, Matter, MCP)"]
```

1. **Ingest:** ESP32-S3/C6 nodes (or multistatic meshes across channels 1/6/11 via TDM) capture per-subcarrier CSI amplitude and phase and stream binary ADR-018 frames over UDP port `5005`.
2. **Signal Conditioning:** `wifi-densepose-signal` filters outliers, removes phase offsets, and separates slow respiratory motion (`0.1–0.5 Hz`), cardiac motion (`0.8–2.0 Hz`), and gross body movement.
3. **Inference & Fusion:** `wifi-densepose-sensing-server` runs presence detection, multi-person counting, fall detection, and optional `.rvf` / `safetensors` models, broadcasting state over WebSockets (`/ws/sensing`), REST (`/api/v1/*`), and MQTT.

### Repository Layout

| Path | Purpose |
|---|---|
| `v2/` | Primary Rust workspace (`sensing-server`, `signal`, `nn`, `hardware`, `vitals`, `bfld`, `homecore-*`, `cog-*`) |
| `firmware/esp32-csi-node/` | ESP-IDF firmware for ESP32-S3 (production), ESP32-C6 (Wi-Fi 6 research), and ESP32-C5 (experimental) |
| `python/` | PyO3 + `maturin` Python bindings published as `ruview` and `wifi-densepose` |
| `ui/` & `dashboard/` | Browser WebGL/three.js visualizations and sensing dashboard |
| `docker/` | Multi-arch Rust & Python Dockerfiles, `docker-compose.yml`, and `docker-entrypoint.sh` |
| `harness/` & `plugins/` | Portable [`@ruvnet/ruview`](harness/ruview/README.md) CLI/MCP harness and Claude Code / Codex plugin |
| `docs/` | [User Guide](docs/user-guide.md), [Build Guide](docs/build-guide.md), [Calibration Guide](docs/calibration-guide.md), and ADRs |
| `archive/v1/` | Deprecated Python v1 prototype (kept for `./verify` proof replay; see [`archive/v1/DEPRECATED.md`](archive/v1/DEPRECATED.md)) |

---

## Model Reality Check

"WiFi → pose" spans three distinct maturity levels in this repository ([ADR-187](docs/adr/ADR-187-archive-v1-deprecation-honest-labeling.md)):

| Tier | Artifact | Verified Status |
|---|---|---|
| **Measured & published** | [`ruvnet/wifi-densepose-pretrained`](https://huggingface.co/ruvnet/wifi-densepose-pretrained) · [`ruvnet/wifi-densepose-mmfi-pose`](https://huggingface.co/ruvnet/wifi-densepose-mmfi-pose) | Presence encoder: **82.3%** held-out temporal-triplet accuracy (`8 KB` int4). MM-Fi 17-keypoint pose model: **82.69%** torso-PCK@20 (**83.59%** ensemble+TTA) on MM-Fi `random_split` (auditable on [AetherArena](https://huggingface.co/spaces/ruvnet/aether-arena)). |
| **First-cut / stubbed runtime** | `v2/crates/cog-pose-estimation/cog/artifacts/pose_v1.safetensors` | Single-ESP32 on-device checkpoint measures **PCK@20 = 3.0% / PCK@50 = 18.5%** on a 217-sample holdout (below the ADR-079 ≥35% target), and `cog-pose-estimation/src/inference.rs` currently returns a `confidence=0` stub. |
| **Deprecated / no weights** | `archive/v1` `DensePoseHead` | Architecture only (random initialization, no checkpoint files). Do not use for pose inference. |

### Supported Hardware

| Option | Hardware | Full CSI | Notes |
|---|---|---|---|
| **ESP32-S3** (recommended) | ESP32-S3 DevKit (~$9/node; 3–6 for mesh) | Yes | Production target for presence, vitals, fall detection, and multistatic mesh ([firmware guide](firmware/esp32-csi-node/README.md)) |
| **ESP32-C6** (research) | ESP32-C6 DevKit (~$6–10) | Yes (Wi-Fi 6) | Dual-target CSI + 802.15.4 sync; TWT & LP-core features under validation ([ADR-110](docs/adr/ADR-110-esp32-c6-firmware-extension.md)) |
| **ESP32 + Cognitum Seed** | ESP32-S3 + [Cognitum Seed](https://cognitum.one) (~$140) | Yes | Adds persistent vector store, kNN room search, Ed25519 witness chain, and [105-cog catalog](https://seed.cognitum.one/store) |
| **Research NICs** | Intel 5300 / Atheros AR9580 (Linux) | Yes (3×3 MIMO) | Full MIMO CSI capture |
| **Any WiFi Host** | Windows / macOS / Linux laptop ($0) | No (RSSI only) | Coarse presence/motion only |

> **Unsupported chips:** Original ESP32 and ESP32-C3 are not supported due to single-core / DSP resource limits.

---

## Configuration

### Key Environment Variables

| Variable | Default | Description |
|---|---|---|
| `RUVIEW_API_TOKEN` | *unset* | Bearer token required for `/api/v1/*` and `/ws/*` on routable binds (Docker exits `64` if unset on `0.0.0.0`) |
| `RUVIEW_ALLOW_UNAUTHENTICATED` | `false` | Explicitly allow unauthenticated access on routable binds (`1`/`true`/`yes`/`on`) |
| `CSI_SOURCE` | `auto` | Docker entrypoint data source: `auto`, `esp32`, `wifi`, or `simulated` |
| `RUVIEW_UDP_BIND` | `127.0.0.1` | UDP bind address for inbound CSI frames (`0.0.0.0` requires `RUVIEW_UDP_ALLOW` or `RUVIEW_UDP_INSECURE_LAN`) |
| `RUVIEW_UDP_ALLOW` | *unset* | Comma-separated IP/CIDR allowlist for inbound UDP CSI frames |
| `RUVIEW_UDP_INSECURE_LAN` | `false` | Opt in to accepting unauthenticated LAN UDP frames without an allowlist |
| `SENSING_BIND_ADDR` / `RUVIEW_BIND_ADDR` | `127.0.0.1` | HTTP/WS bind address (`docker-entrypoint.sh` defaults `RUVIEW_BIND_ADDR=0.0.0.0`) |
| `RUVIEW_PRIVACY_MODE` | `false` | Strips heart rate, breathing rate, and pose keypoints from REST, WS, MQTT, and Matter outputs |
| `MODELS_DIR` | `data/models` | Directory scanned for `.rvf` model containers |
| `RUVIEW_MQTT` / `RUVIEW_MQTT_HOST` | `false` / `localhost` | Enable Home Assistant MQTT auto-discovery publisher and set broker host |

### Key `sensing-server` CLI Flags & Endpoints

| CLI Flag | Default | Description |
|---|---|---|
| `--http-port` | `8080` (`3000` in Docker) | HTTP port for the web UI and REST API |
| `--ws-port` | `8765` (`3001` in Docker) | WebSocket port for `/ws/sensing` |
| `--udp-port` | `5005` | UDP port listening for ESP32 CSI frames |
| `--source` | `auto` | Input source (`auto`, `esp32`, `wifi`, `mediatek`, `simulated`) |
| `--model <PATH>` | *none* | Load a `.rvf`, `model.safetensors`, or `model.rvf.jsonl` bundle |
| `--privacy-mode` | `false` | Strip biometric outputs while keeping presence, motion, and person count |
| `--mqtt` | `false` | Enable Home Assistant MQTT auto-discovery (`--mqtt-host`, `--mqtt-port`, `--mqtt-tls`) |
| `--benchmark` | `false` | Run the 1,000-frame vital-sign detection benchmark and exit |

**Core Endpoints:** `GET /health` · `GET /api/v1/status` · `GET /api/v1/sensing/latest` · `GET /api/v1/vital-signs` · `GET /api/v1/pose/current` · `GET /api/v1/zones` · `WS /ws/sensing`

---

## Integrations & Documentation

- **Smart Home:** [Home Assistant + Matter Integration](docs/integrations/home-assistant.md) · [Apple Home & HomePod Guide](docs/user-guide-apple-homepod.md)
- **Hardware & Firmware:** [ESP32 CSI Node README](firmware/esp32-csi-node/README.md) · [ESP32-C6 Runbook](firmware/esp32-csi-node/RUNBOOK.md) · [Calibration Guide](docs/calibration-guide.md)
- **AI Agent Tooling:** [`@ruvnet/ruview` MetaHarness](harness/ruview/README.md) · [`@ruvnet/rvagent` MCP Server](tools/ruview-mcp/README.md) · [Claude Code & Codex Plugin](plugins/ruview/README.md)
- **Privacy & Architecture:** [BFLD Privacy Layer](v2/crates/wifi-densepose-bfld/README.md) · [User Guide](docs/user-guide.md) · [Build Guide](docs/build-guide.md) · [205 ADRs](docs/adr/README.md)

---

## License

MIT — see [LICENSE](LICENSE).

If RuView is useful in your sensing or smart-home setup, consider starring the repository so others can find it.
