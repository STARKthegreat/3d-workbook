markdown
# Running a Marketing Factory in T3 Code

**Source:** Guide shared by [@boringmarketer](https://x.com/boringmarketer) (Dec 2026)  
**Core idea:** Use T3 Code (free open-source control plane) as a local inbox so multiple AI models work on the same marketing folders with shared context, cross-lab reviews, and a human gate.

**22-day real usage snapshot:**
- 6.49B tokens
- 57,812 tool runs
- 0 code pull requests (pure marketing work)
- 459 of 460 agent handoffs crossed to a different AI lab

---

## Why T3 Code Beats Browser Tabs

| Workflow              | 5 Browser Tabs (old way)          | T3 Code on Local Folders                  |
|-----------------------|-----------------------------------|-------------------------------------------|
| Context               | Re-paste docs into every chat     | All models read the same local files      |
| Second opinion        | Copy draft + re-explain           | One model delegates to another            |
| Visual QA             | Upload screenshots back and forth | Signed-in browser + element picker        |
| Secrets & keys        | Paste into chat history           | `/secret` private local input             |
| Extra cost            | $100–400/mo wrappers              | $0 extra (bring your own AI plans)        |

**Mental model:** Food court, not kitchen. T3 Code adds $0 on top of the AI subscriptions you already pay for.

---

## 4-Model Lineup (Real Data)

| Model            | Primary Role                          | 22-day Volume | Signature                          |
|------------------|---------------------------------------|---------------|------------------------------------|
| Claude Opus 5.6  | Strategy, hooks, voice, decks, pages  | 1.92B (30%)   | Highest output tokens per turn     |
| GPT-6.3 Astra    | Blind QA, critic, fact auditor        | 2.35B (36%)   | Shortest replies, most reads       |
| Gemini 4 Neon    | Paid Ads, SEO/AEO, research, video    | 2.11B (33%)   | Highest turn count                 |
| DeepSeek V4.1    | Cheap bulk research                   | 0.11B (2%)    | ~$0.12/task via Pi + OpenRouter    |

**Key observation:** Almost all handoffs (99.8%) go to a different lab. Never let the model that wrote something grade its own work.

---

## Cross-Lab Handoff Pattern

Typical flow for big offers, strategy, ad audits, or decks:

1. **Creative seat** → Claude (angle, voice, draft)
2. **Blind critic seat** → GPT Astra (attacks claims, finds weak logic)
3. **Research seat** → Gemini (videos, CSVs, studies)

**Starter rule to send your agent:**
> Before showing me finished copy, decks, ad audits, or strategy, delegate a blind review to GPT-6.3 Astra (or Gemini). Pass ONLY the brief, raw source data, and draft. Leave out your own explanation. Quote the weakest line, catch unsupported claims, and fix the top 3 gaps before handing it back.

---

## What Marketing Work Actually Runs in T3

| Lane                  | Example Runs | Who Leads          |
|-----------------------|--------------|--------------------|
| Video & thumbnails    | 196          | Claude + Neon      |
| Paid Ads (Meta/Google)| 133          | Neon + Claude      |
| Strategy & offers     | 76           | Claude + Astra     |
| Carousels & decks     | 48           | Claude + Astra     |
| SEO & AEO checks      | 27           | Neon + Claude      |
| Bulk deep research    | 38+          | DeepSeek (Pi)      |

**Overnight work:** Hundreds of turns can run between 11 PM and 7 AM (scheduled briefs, data pulls, audits). Nothing publishes or spends money until the human says yes.

---

## Folder Setup (Zero Git Drama)

Recommended structure:
~/Code// ← Canonical live copy (only edit here) ~/Code/_archive/ ← Retired versions (read-only) ~/Organized/Screenshots/ ← Auto-found for visual QA ~/Organized/Business/ ← Private finance/tax/legal (never in Git)


**Create a simple map file** (`~/.agents/MACHINE_MAP.md`) that every agent reads first so they know which folders are live vs archived vs private.

---

## The One-Page AGENTS.md

Keep a single tight file (not a 20-page brand bible) that every model reads:

# AGENTS.md

Who we are: [1 sentence on offer, buyer, and core promise]

Voice: plain words, short sentences, real receipts. No em dashes, no hype words (revolutionary, game-changer, insane).

Bad: "Unlock next-gen AI leverage to elevate your funnel."
Good: "Here is the 4-model setup behind 459 cross-lab checks."

Privacy: never put client names, private revenue, or API keys in public drafts.

Council rule: before showing me finished copy, decks, or audits, 
delegate a blind review to GPT-6.3 Astra (or Gemini 4 Neon) with 
ONLY the brief, source data, and draft. Leave out your rationale.

Cache rule: keep 1 model per chat. Never swap models mid-thread.

Human gate: draft freely. Never publish, send, or spend without my explicit yes.
Tip: Point a 1-line CLAUDE.md at this file so all labs obey the same rules.

Practical T3 Code UX Tricks
Feature	Shortcut / How	Everyday Use
Signed-in browser	Side pane	Live page QA with element picker
Drag chat into chat	Drag & drop	Hand draft to another model without cache wipe
Snap any Mac window	Shift+Shift	Drop competitor ads straight into chat
Live 3-seat council	Shift+click	Send one prompt to Claude + Astra + Neon
Side question	/btw	Quick check without interrupting main draft
Private login form	/secret	Enter API keys without touching chat history
Start Tonight (15 Minutes)
Install T3 Code free at t3.codes. Connect Claude + one other model (Astra/Codex or Neon/Antigravity). Turn Zen mode ON, Full Access OFF.
Pick one weekly marketing folder (posts, ads/SEO, or landing pages). Keep it in Local mode.
Save the 1-page AGENTS.md above with 3 real Bad → Good voice examples from your brand.
Run one blind cross-lab check using the starter message.
(Optional later) Add DeepSeek via Pi for cheap bulk research.
First council prompt to try:

Read AGENTS.md and [source file]. Draft [landing page / ad audit]. Before showing me draft one, delegate a blind audit to GPT-6.3 Astra (or Gemini 4 Neon) with ONLY the brief, source, and draft. Fix the top 3 gaps first. Never publish without my yes.

Key Principles
Cross-lab reviews beat same-model self-grading.
Shared local files eliminate copy-paste friction.
Prompt caching (keep one model per thread) saves 70–84% on repeated context.
Human gate remains mandatory — agents draft, humans decide what ships.
One tight page of rules outperforms long brand bibles.
This is a structured summary of the visual guide shared by @boringmarketer. Model names and exact volumes reflect late-2026 usage and will evolve.
