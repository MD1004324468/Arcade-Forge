# README.md - Arcade Forge

# 🕹️ ARCADE FORGE // Offline Procedural Game Compiler
**Arcade Forge** is a 100% self-contained, single-file HTML5 procedural game generator and retro-hardware workstation. Mix and match gameplay architectures, CRT phosphor palettes, physics mutators, and deterministic seeds to compile and play complete arcade games right in your browser—with zero external dependencies or internet connection required.
[![Play Live](https://img.shields.io/badge/PLAY_LIVE-GitHub_Pages-f59e0b?style=for-the-badge)](https://md1004324468.github.io/Arcade-Forge/)
---## ✨ Features* **4 Playable Arcade Engines:**
  * **STARFIGHTER (`SHMUP`)**: Horizontal bullet-wave space shooter with plasma interceptors, ship pitch tilt, and exhaust trails.
  * **CRYPT CRAWL (`MAZE`)**: Procedural relic-hunting maze crawler with wall-sliding physics and phase-dash invulnerability.
  * **VECTOR DASH (`JUMP`)**: High-speed gravity runner with variable jump height, double-jump, and hazard spikes.
  * **CORE RUSH (`ARENA`)**: Arena survival harvester with turbo boost afterimages and magnetic energy cores.* **Deterministic Seed Compiler**: Enter any custom seed (e.g., `NOVA-77`) or roll a new one to deterministically generate layouts, enemy patterns, and cartridge titles.* **Hardware Mutators & Palettes**: Switch between 4 display palettes (*Amber CRT*, *Synthwave*, *DMG-01 Olive*, *Cobalt VFD*) and 4 clock/physics mutators (*1.0x Standard*, *1.45x Overclocked*, *1.45x Heavy Chassis*, *1.8x Swarm Overflow*).* **100% Offline & Zero Dependencies**: Built with pure vanilla HTML, CSS, and JavaScript—using Web Audio API for synthesized 8-bit sound effects, native system font stacks, and `localStorage` for offline high-score persistence.* **Desktop & Mobile Ready**: Full keyboard support (`WASD` / `Arrow Keys` + `Space`) plus an adaptive on-screen D-pad and fire button for touch devices.
---## 🎮 Controls
| Engine | Movement | Action (`Space` / `FIRE`) |
| :--- | :--- | :--- |
| **Starfighter** | `WASD` / `Arrow Keys` | Fire plasma bolts |
| **Crypt Crawl** | `WASD` / `Arrow Keys` | Phase-dash (brief invulnerability) |
| **Vector Dash** | `W` / `Up` | Jump & Double-Jump (hold for higher arc) |
| **Core Rush** | `WASD` / `Arrow Keys` | Hold for Turbo Boost |
---## 🚀 Running Locally
No build tools, servers, or packages are required:
1. Download or clone this repository.2. Double-click **`index.html`** to open it in any modern web browser—even completely offline.


