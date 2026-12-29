# AI 3D Character Creation Pipeline

> **Summary:** A curated stack of 12 free open-source repositories designed to let **Claude Code (Opus 5.6)** build game-ready 3D characters—covering Blender integration, base bodies, faces, hair, clothing, rigging, animations, and web previews.

## Quick Start: Start With These 3

Begin with the core trio, and save the remaining 9 repos for when hair, clothes, or hand animations need extra polish:

1. **MCP for Blender** — Connects Claude directly inside your open Blender session.
2. **Blender Skills** — Gives Claude 28 specialized skills for skeletons, hair, clothes, and lighting.
3. **MPFB** — Generates a ready-made human base mesh in Blender with customizable proportions.

## The Complete 12-Repo Stack

### 1. Plug Claude Into Blender

| # | Repository | Stars | Purpose | Link |
| --- | --- | --- | --- | --- |
| 1 | **MCP for Blender** | 42K | Claude works right inside your open Blender | `github.com/ahujasid/mcp-f…` |
| 2 | **Blender Skills** | 7.9K | 28 skills for skeletons, hair, clothes, and lighting | `github.com/EL4CTEO/blende…` |

### 2. Pick One Body

| # | Repository | Stars | Purpose | Link |
| --- | --- | --- | --- | --- |
| 3 | **MPFB** | 1K | Ready human base mesh in Blender; set your own proportions | `github.com/makehumancommu…` |
| 4 | **Humanoit** | 8.4K | Face, eyes, hair, and outfit in one browser tab (no Blender needed) | `github.com/azakhary/human…` |

### 3. Give It a Face

| # | Repository | Stars | Purpose | Link |
| --- | --- | --- | --- | --- |
| 5 | **GNM** | 10.9K | Google model that turns a photo or video into a 3D head (tongue included) | `github.com/google/GNM` |
| 6 | **Charbaby** | 441 | Turns a folder of photos into a full character *(early build; requires NVIDIA GPU for reasonable speed)* | `github.com/directed-games…` |

### 4. Hair and Clothes

| # | Repository | Stars | Purpose | Link |
| --- | --- | --- | --- | --- |
| 7 | **Mesh-2-Hair** | 632 | Converts a solid hair blob into combable, cuttable strands | `github.com/vibegameengine…` |
| 8 | **GarmentCode** | 625 | Sewing patterns in code, cut to your character's measurements (e.g., pencil skirt) | `github.com/maria-korostel…` |

### 5. Make It Move

| # | Repository | Stars | Purpose | Link |
| --- | --- | --- | --- | --- |
| 9 | **GameRig** | 447 | Generates a skeleton specifically built for game engines | `github.com/Arminando/Game…` |
| 10 | **Handcraft** | 557 | 64 ready-made hand animations (including catching a ball) | `github.com/kevintngo/hand…` |
| 11 | **Kimodo** | 4.9K | Text-to-motion: type a move and NVIDIA's model animates it | `github.com/nv-tlabs/kimodo` |

### 6. Show It Off

| # | Repository | Stars | Purpose | Link |
| --- | --- | --- | --- | --- |
| 12 | **Three.js** | 123K | Put your character on a web page for interactive 360° preview | `github.com/mrdoob/three.js` |

## Suggested Setup Checklist

* [ ] Install **MCP for Blender**, **Blender Skills**, and **MPFB**.
* [ ] Paste this list into Claude Code and describe your character's look and proportions.
* [ ] *(Optional)* Add **GNM** or **Charbaby** for photo-based likenesses, or swap MPFB for **Humanoit** if you prefer a browser workflow.
* [ ] Layer in **Mesh-2-Hair** and **GarmentCode** for detailed hair and custom-fitted outfits.
* [ ] Rig and animate with **GameRig**, **Handcraft**, and **Kimodo**.
* [ ] Export to **Three.js** to inspect and share your character in the browser.

> *Note: Several repository URLs in the original post were truncated (`…`). You can resolve the full GitHub paths directly when cloning them into your workspace.*