# AI 3D Game Studio Blueprint

> **Source:** [Original Post by @0xPromptz](https://x.com/0xPromptz/status/2137639742392893892?WB=ErX_baU7YMcTVDCjhis)  
> **Summary:** A curated stack of 20 free open-source repositories (516K+ combined GitHub stars) designed to turn **Claude Code (Opus 5.6)** into a complete 3D game development studio covering worlds, physics, characters, audio, and automated testing.

---

## Quick Start: Start With These 3

Instead of loading all 20 repositories at once, start with the core trio:

1. **Claude Code Game Studios** — Orchestrates the game-building workflow from your prompts.
2. **Three.js** — Renders your 3D game directly in the browser.
3. **Blender MCP** — Lets Claude create 3D models and levels directly inside Blender.

---

## The Complete 20-Repo Stack

### 1. Engine & World
| # | Repository | Stars | Purpose | Link |
| :- | :--- | :--- | :--- | :--- |
| 1 | **Claude Code Game Studios** | 44.9K | Describe your game and Claude builds it for you | `github.com/Donchitos/Clau…` |
| 2 | **Three.js** | 123.2K | Make 3D games that open right in your browser | `github.com/mrdoob/three.js` |
| 3 | **React Three Fiber** | 34.7K | Build 3D games with simple React code | `github.com/pmndrs/react-t…` |
| 4 | **Drei** | 10.4K | Pre-built cameras, lights, and controls ready to use | `github.com/pmndrs/drei` |
| 5 | **Three Geospatial** | 1.9K | Realistic clouds, sky, and sunsets for your game | `github.com/takram-design-…` |

### 2. Physics & Movement
| # | Repository | Stars | Purpose | Link |
| :- | :--- | :--- | :--- | :--- |
| 6 | **Rapier** | 6.6K | Realistic physics (cars crash, boxes fall) | `github.com/dimforge/rapier` |
| 7 | **Ecctrl** | 829 | Ready-made character controller (walk, run, jump) | `github.com/pmndrs/ecctrl` |
| 8 | **Recast Navigation** | 469 | Pathfinding so enemies chase players and navigate walls | `github.com/isaac-mason/re…` |
| 9 | **three-bvh-csg** | 974 | Real-time geometry cutting (e.g., blowing holes in walls) | `github.com/gkjohnson/thre…` |

### 3. Characters & Effects
| # | Repository | Stars | Purpose | Link |
| :- | :--- | :--- | :--- | :--- |
| 10 | **img2threejs** | 24.1K | Send a photo and Claude rebuilds it in 3D | `github.com/img2threejs/im…` |
| 11 | **TRELLIS.2** | 14.1K | Upload one image and generate a full 3D model | `github.com/microsoft/TREL…` |
| 12 | **UniRig** | 3K | Adds bones/rigging to any 3D character for animation | `github.com/VAST-AI-Resear…` |
| 13 | **glTF Transform** | 2.2K | Compresses 3D files so your game loads faster | `github.com/donmccurdy/glT…` |
| 14 | **three.quarks** | 1.6K | Explosions, sparks, and magic particle effects | `github.com/Alchemist0823/…` |
| 15 | **Tone.js** | 15.2K | Music and procedural sound effects | `github.com/Tonejs/Tone.js` |

### 4. Build & Test
| # | Repository | Stars | Purpose | Link |
| :- | :--- | :--- | :--- | :--- |
| 16 | **Blender MCP** | 42.2K | Claude creates 3D models and levels in Blender | `github.com/ahujasid/mcp-f…` |
| 17 | **Unity MCP** | 17.1K | Claude builds your game right inside Unity | `github.com/CoplayDev/unit…` |
| 18 | **Godot AI** | 4.4K | Claude builds and tests your game in Godot | `github.com/hi-godot/godot…` |
| 19 | **Chrome DevTools MCP** | 64.9K | Shows Claude why your game lags / profiles performance | `github.com/ChromeDevTools…` |
| 20 | **Playwright** | 103.7K | Automated playtesting so Claude finds bugs | `github.com/microsoft/play…` |

---

## Suggested Setup Checklist

- [ ] Set up **Claude Code Game Studios** with **Three.js** and **Blender MCP**.
- [ ] Verify basic scene rendering, camera, and lighting.
- [ ] Add **Rapier** and **Ecctrl** once you need physics and player movement.
- [ ] Layer in **UniRig**, **glTF Transform**, **three.quarks**, and **Tone.js** for polish.
- [ ] Connect **Chrome DevTools MCP** and **Playwright** for performance profiling and bug hunting.

> *Note: Several repository URLs in the original post were truncated (`…`). You can resolve the full GitHub paths directly when cloning them into your workspace.*