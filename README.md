<div align="center">

<h1>SoulCue</h1>

<p>
  <strong>Local-first, modular AI filmmaking &amp; four-stem audio finishing workstation</strong><br/>
  <em>Deterministic DAG orchestration · Zero-hardcoded ComfyUI slots · Fast CPU-only remixing</em>
</p>

<p>
  <strong>本地优先的模块化 AI 影视与四轨音画后期工作站</strong><br/>
  <em>确定性 DAG 编排 · 去节点硬编码插件槽 · 纯 CPU 秒级无损重混</em>
</p>

<p>
  <a href="#roadmap"><img src="https://img.shields.io/badge/Status-V2%20Architecture%20Preview-blueviolet?style=flat-square" alt="Status" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-blue?style=flat-square" alt="License: AGPL-3.0" /></a>
  <a href="#license--commercial-use"><img src="https://img.shields.io/badge/Commercial-Dual%20License-orange?style=flat-square" alt="Commercial Dual License" /></a>
  <a href="#architecture-advisory--remote-consulting"><img src="https://img.shields.io/badge/Remote%20Advisory-Available-brightgreen?style=flat-square" alt="Remote Advisory Available" /></a>
</p>

<p>
  <a href="#showcase">Showcase</a> ·
  <a href="#studio-workstation-preview">Studio UI</a> ·
  <a href="#why-soulcue">Why SoulCue</a> ·
  <a href="#high-level-architecture">Architecture</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#中文简介">中文简介</a> ·
  <a href="#architecture-advisory--remote-consulting">Consulting</a>
</p>

</div>

---

<a id="showcase"></a>
## 🎬 Showcase

> **Real-world early-user production** created and finished end-to-end with the SoulCue pipeline — combining synchronized visual storytelling, dialogue/narration, Foley soundscapes, ambient beds, and dynamic music ducking. *Shared with the creator's permission.*
>
> **早期用户真实作品**：使用 SoulCue 管线端到端制作并完成四轨音画合片（已征得创作者本人同意展示，建议开启声音观看）。

https://github.com/user-attachments/assets/a071d912-7626-476a-86b0-fbda6dd7639e

<p>
  <a href="https://www.youtube.com/shorts/R1MehoxvAC0">
    <img src="https://img.shields.io/badge/YouTube-Watch%20Full%2075s%20HD%20Cut-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch Full 75s Cut on YouTube" />
  </a>
</p>

> *Above: 16s 1080p high-bitrate preview (inline GitHub playback). Watch the full 75s version in full resolution on [YouTube](https://www.youtube.com/shorts/R1MehoxvAC0)（上方为 16 秒 1080p 高码率首页预览，点击按钮观看 75 秒完整高清版）.*

---

<a id="studio-workstation-preview"></a>
## 🖥 Studio Workstation Preview

> Captured from the battle-tested **V1 production workstation** — currently being cleanly rewritten into the open-source **SoulCue V2** (`React 19 + SSE + SQLite WAL`) architecture.
>
> *以下截图来自已跑通真实生产的 V1 工作台原型（现正按工业级标准重构为开源 SoulCue V2 React 19 + SSE 架构；内部私有规则与加速参数已脱敏）：*

### 1. Storyline → Dramatic Beat Breakdown & Golden-Window Pacing
Automatic beat decomposition, audio-mode distribution (dialogue / voiceover / silent action), and audio-contract drift guardrails.

![SoulCue Step 1 - Storyline to Dramatic Beat Breakdown](docs/assets/studio-step1-story.png)

### 2. Per-Shot Four-Stem Audio & Vocal Ducking Control
Independent per-shot controls for voice performance (hot re-roll & take history), spatial Foley SFX with additive vocal ducking, and music/vocal cue insertion.

![SoulCue Step 2 - Four-Stem Audio and Shot Fine-Tuning](docs/assets/studio-step2-stems.png)

### 3. Deterministic Stage A/B/C Review, Per-Shot Reroll & Fast CPU Remix
Stage-level progress tracking, frozen-snapshot drift detection, single-shot seed reroll without re-rendering dialogue or neighboring shots, and **2–3s CPU-only remix** after audio/BGM edits.

![SoulCue Step 3 - Pipeline Review, Drift Guard and Fast CPU Remix](docs/assets/studio-step3-review.png)

---

<a id="why-soulcue"></a>
## ✨ Why SoulCue

Most AI video tools stop at generating silent clips — forcing creators to repeat expensive GPU renders whenever audio pacing, sound effects, or background music change.

**SoulCue** decouples generative media production from broadcast-grade audio finishing:

- **Four-Stem Audio Finishing & Fast CPU Remix**: Dialogue/narration, Foley SFX, ambience, and music cues are cleanly isolated. Adjusting volumes, ducking, SFX, or music cues runs through a **fast, deterministic CPU-only remix path** — zero redundant GPU re-renders.
- **Pluggable 5-Slot Engine (Local + Cloud)**: Swap local ComfyUI workflows and cloud video/audio APIs cleanly across `keyframe`, `video`, `tts`, `foley`, and `music` slots, plus optional cross-stage upscaling and graceful degradation for minimal setups.
- **Zero Hardcoded Node IDs**: Built-in presets and user custom ComfyUI workflows run through a unified declarative contract — eliminating brittle Python node-ID patching.
- **Deterministic & Crash-Resilient**: Local-first durable state, single-flight GPU arbitration, scoped atomic updates, and event-driven progress streaming (SSE).

---

<a id="high-level-architecture"></a>
## 🏗 High-Level Architecture

```mermaid
flowchart LR
    UI["Event-Driven Studio UI (React + SSE)"] --> API["Thin API & Services (FastAPI · DAG Scheduler)"]
    API --> STATE["Durable Local State (SQLite WAL + Asset Store)"]
    API --> SLOTS["Pluggable Slot Engine (Local ComfyUI / Cloud APIs)"]
    SLOTS --> S1["Core Slots: Keyframe · Video · TTS"]
    SLOTS --> S2["Optional Slots: Foley · Music · Upscale"]
    S1 --> MIX["Deterministic 4-Stem Audio & Video Finishing (CPU)"]
    S2 --> MIX
    MIX --> OUT["Broadcast-Ready Master Output"]
```

> **Engineering Philosophy**: Strict one-way layered architecture, fully typed domain contracts, offline automated test pyramid, and zero vendor lock-in.

---

<a id="roadmap"></a>
## 🗺 Roadmap

SoulCue V2 is currently undergoing a ground-up clean-room engineering rewrite for public open-source release:

- [x] **Phase 1** — Core Domain Layer, Content-Addressed Asset Ledger & Durable Local State
- [x] **Phase 2** — Pluggable 5-Slot Provider Engine, Declarative Workflow Runner & GPU Arbiter
- [x] **Phase 3** — Deterministic DAG Orchestration, Durable Job Queue, Thin API & SSE Streaming
- [ ] **Phase 4** — Event-Driven Studio Frontend, Four-Stem Timeline UI & **Public Alpha Code Release** *(In Progress)*

⭐ **Star** or **Watch** this repository to be notified when the Public Alpha code drops.

---

<a id="中文简介"></a>
## 🇨🇳 中文简介

**SoulCue** 是一款面向短剧、漫剧、文旅与独立创作者的**本地优先（Local-First）、模块化 AI 影视与四轨音画后期工作站**。

传统 AI 视频工具往往只解决“无声抽卡”，一旦调整配乐、拟音或剪辑节奏就容易牵一发动全身。SoulCue 的核心设计目标：

1. **四轨音画后期与纯 CPU 秒级重混**：将对白/旁白、Foley 拟音、环境底噪与配乐分层解耦；调整后期音轨与混音参数**无需重新消耗 GPU 渲染视频**，走纯 CPU 确定性快速合片。
2. **五槽位可插拔引擎（本地 + 云端热切换）**：统一抽象关键帧、视频、配音、拟音、配乐五大核心槽位及跨阶段超分增强，支持本地 ComfyUI 与云端异步模型无感切换，可选槽位支持优雅降级。
3. **告别 ComfyUI 节点 ID 硬编码**：官方预设与用户自定义工作流通过声明式契约统一接入，自动校验节点与环境依赖。
4. **工业级确定性工程底座**：本地持久化状态机、单卡显存安全仲裁、断点续跑与 SSE 实时事件流驱动，告别长链路生产中的状态漂移与并发脏写。

> 当前 V2 正在进行面向开源发布的洁净重构（Phase 1–3 核心后端架构已就绪，Phase 4 前端工作台与首批公开 Alpha 源码即将发布）。欢迎 **Star / Watch** 关注后续更新！

---

<a id="architecture-advisory--remote-consulting"></a>
## 🤝 Architecture Advisory & Remote Consulting

SoulCue is architected and maintained by an independent **AI Systems Architect** specializing in production multimodal pipelines and local/hybrid GPU engineering.

Available for **part-time remote consulting, technical advisory, and custom pipeline delivery** for startups, studios, and engineering teams（承接远程兼职架构顾问、AIGC 生产管线设计与私有化落地咨询）:

- **AIGC Production Pipeline Architecture**: Deterministic multi-stage video/audio orchestration, reliable state machines, and cost-efficient hybrid local/cloud routing.
- **ComfyUI & Consumer/Heterogeneous GPU Engineering**: Turning fragile research workflows into production plugin services, VRAM budgeting, and inference optimization.
- **Reliable AI-Native Full-Stack Systems**: Spec-driven architecture design, clean Python/FastAPI + React/TypeScript delivery, and testable backend engineering.

📬 **Contact**:
- Email: `410686931@qq.com`
- GitHub Discussions: [github.com/rtsfan1024/soulcue/discussions](https://github.com/rtsfan1024/soulcue/discussions)

---

<a id="license--commercial-use"></a>
## 📄 License & Commercial Use

SoulCue is dual-licensed:

1. **Open Source (`AGPL-3.0`)**: Free for personal creators, local workflows, learning, and open-source projects.
   - **Your outputs belong 100% to you**: Videos, audio stems, and creative assets produced with SoulCue are completely free for commercial use and are **not** subject to AGPL copyleft.
   - **作品版权 100% 归创作者所有**：使用 SoulCue 生成与混音输出的视频/音频成品可自由商用，不受 AGPL 传染。
2. **Commercial License**: Required if you intend to integrate SoulCue into proprietary closed-source software, rebrand/redistribute it commercially, or operate a closed-source hosted SaaS based on SoulCue.
   - Commercial licensing, Pro plugins & custom enterprise deployment inquiries: `410686931@qq.com`
