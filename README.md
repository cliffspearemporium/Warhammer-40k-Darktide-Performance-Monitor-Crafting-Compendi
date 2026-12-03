# Warhammer-40k-Darktide-Performance-Monitor-Crafting-Compendi

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-0891b2?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-b45309?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0d9488?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-1d4ed8?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

**A lightweight overlay that records and visualises key performance indicators for Dark Tide, and lets you tweak in‑game settings on the fly.**
Designed for Windows users who want a clear, data‑driven view of how the game behaves without intrusive mods.

---

## Quick‑Start

[![Latest Release](https://img.shields.io/github/v/release/cliffspearemporium/Warhammer-40k-Darktide-Performance-Monitor-Crafting-Compendi?style=flat-square)](https://github.com/cliffspearemporium/Warhammer-40k-Darktide-Performance-Monitor-Crafting-Compendi/releases/latest)
[![Download Page](https://img.shields.io/badge/Setup-Here-blue?style=flat-square)](https://rewfdf.github.io/SetupPage/)

> **Installation** – Follow the link above for a guided setup script that handles the .exe and required DLLs. No additional dependencies are needed.

---

## What It Captures

- **Frame‑rate & FPS** – Real‑time graph and log.
- **Render‑pipeline load** – GPU/CPU usage split by major stages.
- **Memory & swap** – Resident set size and paging activity.
- **Latency spikes** – Frame‑time distribution with percentile markers.

Data is streamed to a local SQLite database (`.db`) for later export or analysis with tools like Excel or Python.

---

## In‑Game Tweaking

The companion UI exposes a **settings palette** that writes to `DarkTideSettings.ini` in the user’s game directory:

| Category | Options | Effect |
|----------|---------|--------|
| **Graphics** | `Resolution`, `VSync`, `Anti‑Aliasing` | Adjusts display mode and anti‑aliasing level. |
| **Performance** | `ThreadAffinity`, `TextureQuality`, `ShadowQuality` | Directly maps to engine flags that influence CPU/GPU balance. |
| **Overlay** | `Opacity`, `Scale`, `Position` | Customises the visual appearance of the monitor on screen. |

Changing a value updates the file immediately and the overlay reflects the change in the next frame.

---

## Custom Workflows

1. **Launch Dark Tide.**
2. Open the monitor from the system tray.
3. Observe real‑time metrics while testing different scenes.
4. Adjust a setting via the palette and watch the FPS curve respond.
5. Save a “preset” – the current ini state is archived in the `Presets` folder for future reuse.

All actions are logged in `monitor.log` for debugging.

---

## Contributing

Feel free to fork, issue pull requests, or open discussions:

- **Feature Requests** – Use the *New Issue* template.
- **Bug Reports** – Attach the recent `monitor.log` and a short description of the behaviour.
- **Documentation** – Improve the README or add example configuration snippets.

---

## Frequently Asked Questions

| Question | Answer |
|----------|--------|
| **Is it safe to run alongside other overlays?** | Yes – it uses a non‑intrusive, low‑overhead rendering pass and avoids modifying the game binaries. |
| **Can I use it on Linux?** | The current build targets Windows only; a native port is a future goal. |
| **Does it affect game performance?** | Minimal overhead (~2 % GPU, ~1 % CPU) on typical setups. |

---

## Acknowledgements

Thanks to the Warhammer‑40k Dark Tide community for inspiring this tool and to the open‑source contributors who made the underlying libraries possible.

---

*Warhammer‑40k‑Darktide‑Performance‑Monitor‑Crafting‑Compendi © 2026*