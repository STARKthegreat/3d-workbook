* Skills

PROMPT 01
--------------------------------------------------
Install these skills globally, each and every one:

To strip out generic AI design tropes ("AI slop") and add smooth animations to a website, combine AI agent design skills/linters with lightweight web animation libraries.
I recommend pairing heydamir/unslop (or felipebasurto/unslop-ui) to refactor generic layouts and copy, then using greensock/GSAP for clean, scroll-triggered motion across plain HTML/CSS/JS or modern frameworks.

1. Repos to "Unslop" AI-Generated UI

These repositories act as Claude Code skills, Cursor rules, or CLI linters that detect and strip out purple gradients, generic bento grids, decorative emojis, and repetitive AI copy.
• heydamir/unslop. An agent skill for Claude Code, Codex, and Gemini CLI that audits your site pass-by-pass like a designer doing a redline review—removing glowing borders, generic gradients, and uneven spacing across React, Tailwind, or plain HTML/CSS.
• felipebasurto/unslop-ui. Focuses heavily on stripping "botsplaining" copy, fake 01 // numbering, unnecessary eyebrow labels, and decorative badges from landing pages and dashboards.
• miqdadbadjuber/anti-slop. A comprehensive ruleset and plugin for AI coding agents that filters out generic UI layouts, cliched text, and bloated code structures before they get written.
• avivgerz-hue/unslop. A zero-dependency CLI linter and MCP server (unslop-mcp) that audits 72 UI/UX craft rules, checks WCAG/APCA contrast, and swaps default AI styles for curated studio design presets.
• yetone/kill-ai-slop. Catalogues 33 common AI design tells with side-by-side plain HTML before-and-after fixes, paired with an agent skill that scans your codebase for those exact patterns.

2. Repos to Add Clean Website Animations

Avoid heavy, bouncy entrance animations on every element (which is itself an AI slop tell). Use these libraries and skills for purposeful, high-performance motion:

Repository	Best For	Stack / Notes
greensock/GSAP	Scroll-triggered reveals, timelines, and smooth page transitions.	Works with vanilla HTML/CSS/JS, React, or Vue; 100% free including ScrollTrigger.
greensock/gsap-skills	Teaching AI agents to write clean GSAP code without breaking layouts.	Agent skill for Claude Code and Cursor.
199-biotechnologies/motion-dev-animations-skill	120fps spring physics, micro-interactions, and gesture animations.	Built around Motion.dev for React, Next.js, and vanilla JS.
DavidHDev/react-bits	Copy-paste animated text, backgrounds, and interactive cards.	Over 200 modular components with Tailwind/CSS variants and MCP support.
LottieFiles/motion-design-skill	Lightweight vector/SVG animations and UI easing choreography.	Uses Disney's 12 principles of animation adapted for web UI.

2. Repos to Add Clean Website AnimationsExport to Sheets

Quick Workflow Tip

If you are using an AI coding assistant, run the unslop skill first to establish strict typography, spacing, and color hierarchy, and add animation second—limiting motion strictly to hero entrances, hover states, and key scroll milestones so the site stays fast and clean.
If you tell me your tech stack (e.g., plain HTML/CSS/JS, Next.js, Tailwind) and which AI coding tool you use (Claude Code, Cursor, Codex, etc.), I can give you the exact install commands and a starter prompt to refactor your page.

install cesartevisual/threejs-skills (or CloudAI-X/threejs-skills) alongside a physics-ready Three.js racing starter like CagriCatik/RaceTrack.
Opus 5.6 features upgraded 3D spatial awareness and physics reasoning, while the skill repository enforces modern Three.js APIs, shaders, and memory cleanup so Opus does not output outdated WebGL boilerplate.

1. Best Claude Skill Repo for Three.js + Opus 5.6

Install one of these into your .claude/skills/ directory so Opus 5.6 automatically loads Three.js WebGL/WebGPU patterns, instanced terrain rendering, and post-processing pipelines:
• cesartevisual/threejs-skills (Best All-in-One). Includes 24 modular skills covering threejs-physics, threejs-particles (ideal for Safari Rally dust plumes and gravel kickup), threejs-spatial-data, threejs-postprocessing, and threejs-performance.
	• Install: npx skills add cesartevisual/threejs-skills --agent claude-code
• CloudAI-X/threejs-skills (Best for Modern r188+ WebGL/Shaders). Prevents outdated CDN/import-map errors and includes dedicated skills for custom shaders, lighting, and instanced geometry (acacia trees, rocks, spectators).
	• Install: npx skills add cloudai-x/threejs-skills

2. Best Three.js Racing Repos to Use as a Reference / Base

Feeding Opus 5.6 a working vehicle-physics architecture lets you focus on Safari Rally specifics (red laterite dirt, mud ruts, water splashes, and Kenyan landscape lighting):

Repository	Physics & Stack	Why It Fits a Safari Rally Game
CagriCatik/RaceTrack	Vanilla Three.js (no build step), custom Ackermann steering & slip-angle drift physics.	Includes off-road country tracks with rolling hills, AI opponents, lap/sector checkpoints, ghost laps, and procedural engine audio.
Yashparmar1125/Car-Game-ThreeJS	React Three Fiber + Rapier (Rust WASM physics).	Built for high-speed off-road terrain with suspension compression, PBR road/dirt maps, and momentum-based chase cameras.
cconsta1/threejs_car_demo	Vanilla Three.js + cannon-es.	Clean, lightweight structure (Car.js, ChaseCamera.js, Environment.js) with Draco-compressed GLB car models and realistic suspension.

2. Best Three.js Racing Repos to Use as a Reference / BaseExport to Sheets

3. Quick Setup Workflow with Opus 5.6

1. Set Opus 5.6 effort to high or xhigh in Claude Code or the API when refactoring your physics loop and terrain heightmap collisions.
2. Add the skill (npx skills add cesartevisual/threejs-skills --agent claude-code) and keep your existing unslop skill active so your HUD, speedometers, and stage-select menus look like a crisp rally broadcast rather than generic neon UI.
3. Prompt Opus 5.6 to separate your fixed-timestep vehicle physics (suspension, lateral gravel grip, handbrake drift) from the requestAnimationFrame Three.js render loop, and use InstancedMesh for roadside acacia trees, bushes, and crowd barriers to hold 60fps in the browser.

------------------------------------------------------------------------------------------------------------------------------------------------------------------------




*12 terms to make your AI-generated 3D games look more realistic ↓

1. procedural noise
    → adds natural texture and imperfections to surfaces
2. normal mapping
    → creates the illusion of bumps and cracks without adding geometry
3. roughness map
    → controls how shiny or matte each surface looks
4. ambient occlusion
    → adds depth by darkening corners and crevices
5. soft directional shadows
    → creates natural shadows with softer edges
6. subsurface scattering
    → simulates light passing through translucent materials
7. planar reflection
    → creates realistic reflections on flat surfaces like water
8. water caustics
    → creates moving patterns of light underwater
9. fresnel rim light
    → highlights the edges of objects depending on the viewing angle
8. volumetric fog
    → adds atmospheric depth through visible haze and light
9. emissive bloom
    → creates a soft glow around bright light sources
10. ACES filmic tone mapping
    → gives your scene cinematic contrast and smoother highlights
