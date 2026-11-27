# E2B OS — The Agent Operating System

A browser-based desktop OS with a three-agent chat layer, wearing E2B's black-and-coral brand. No backend, no build step, no dependencies.

**Live app:** https://aigobuild.github.io/ArtGalleryApp/

> Built by an E2B team member as a demo of what an agent-controlled desktop looks like.
> The E2B branding is representation, not integration — **there is no E2B API key or live sandbox behind this.** See [What is real and what is not](#what-is-real-and-what-is-not).

---

## What this is

E2B OS is a self-contained desktop simulator that runs entirely in the browser. On top of the stock desktop shell sits a chat layer with three local agents that actually control the OS:

| Agent | Colour | Controls |
|---|---|---|
| **Main · Orchestrator** | coral | Takes one brief and routes it to the right agent, or to the computer |
| **Bot 01 · Computer** | green | Windows: open, close, focus, maximize, tile, cascade, terminal |
| **Bot 02 · Designer** | blue | Wallpaper, accent theme, icon layout, panel transparency |
| **Bot 03 · Files** | amber | The real `OS.fs` filesystem: list, read, write, rename, delete |

The main panel is 600×118 px and centered, modelled on Arthur's Physics Box. The agent panels sit compactly on the left and right edges — Bot 01 and Bot 02 at the top corners, Bot 03 at the bottom left — clear of the icon row.

## The computer demo

Above the orchestrator sits a **Computer** panel: a browser surface plus a live action trace. Type into the main panel and watch it drive.

```
open example.com
search for e2b
scroll down
screenshot
```

Every action is logged with the `e2b-desktop` method it maps to, so the trace reads like the real SDK:

| You type | Trace shows |
|---|---|
| `open example.com` | `desktop.launch("google-chrome", "https://example.com")` |
| `search for e2b` | navigates + `desktop.write(...)` |
| `scroll down` | `desktop.scroll("down", 3)` |
| `screenshot` | `desktop.screenshot() → PNG` |
| `type hello` | `desktop.write("hello")` |

A pill labelled **Computer** sits at the bottom center of the screen so it's unambiguous what the demo is showing: E2B computer control, driven by natural-language orchestration from the main panel.

**What this demonstrates:** an orchestrator turning natural language into computer actions — the shape of what E2B is becoming. **What it does not do:** there is no sandbox behind it. The actions run against an iframe in this page, not a microVM. Sites that refuse framing show an honest "page blocked" state rather than pretending to load.

## Try it

Type these into the green Bot 01 panel:

```
open notepad
open devspace
tile
run dir
```

Into the blue Bot 02 panel:

```
theme amber
wallpaper abstract
icons compact
transparency off
```

Into the amber Bot 03 panel — these genuinely write to the OS filesystem:

```
ls Documents
write plan.txt launch thursday
cat plan.txt
mkdir Projects
find txt
open plan.txt
```

Then into the center Main panel — this routes automatically, with computer actions taking priority:

```
open example.com
search for e2b
set up a design workspace
list my files
```

## The desktop

Fourteen icons across the top, spread full width in a single row with no scrollbar: the eight stock apps (File Explorer, Browser, Notepad, Terminal, Calculator, Paint, Settings, About) plus six overflow folders for the wider portfolio builds.

Every icon is a **glossy 3D tile** — a bevelled surface with a lit top edge, a shadowed bottom edge, a specular streak across the upper face, and a coloured glow cast onto the desk beneath it. Each app has its own colour identity (amber for File Explorer, blue for Browser, near-black for Terminal, pink for Paint, violet for Cinematic Set). Hovering lifts the tile 3px, scales it to 107%, and tips it 9° back on its X axis; clicking presses it in. The taskbar buttons share the same treatment so the header row and the dock feel like one system.

The login screen carries the motion background and no chat panels — the agents only appear once the desktop is unlocked.

## The background

The desktop sits on E2B's identity, rendered live on a `<canvas>` layer — no image asset, no external request, no video file. **True black deep space, no warm colour anywhere.**

- **Starfield:** 376 stars across three depth layers (220 far, 110 mid, 46 near). Each layer has its own size, brightness and drift speed, so the field has genuine parallax rather than uniform motion. The nearest stars get four-point cross flares and precess slowly toward the lower right.
- **Nebula:** five soft cold clouds in blue, violet and teal, drifting on independent paths and wrapping at the edges — weighted toward the corners so the centre stage stays dark
- **Spiral band:** a faint diagonal dust lane raking across the field
- **Vignette:** radial darkening toward the corners that keeps focus centre-stage and conceals the drift wrap
- **The wordmark:** an outlined **e2b** floats through the open stage on a 34-second orbit, rotating gently and fading between 34% and 85% as it moves. It is deliberately confined to the gaps around the panels — the panels are opaque glass, so a mark passing behind them would simply vanish.

Performance and accessibility are handled explicitly: the canvas is capped at 30fps, scaled to the device pixel ratio, pauses on `visibilitychange`, and falls back to a single static frame when `prefers-reduced-motion: reduce` is set. The same media query disables the icon lift and the wordmark orbit.

Panels use dark glass at 62% opacity with a 26px blur. A small `e2b · the agent cloud` watermark sits in the bottom-right corner at 34% opacity, parked **above** the taskbar so it can never collide with the clock, network, volume or date — and hidden entirely below 700px viewport height.

Nothing is layered above app content. Both the canvas and the wordmark are `pointer-events: none` and sit below every window.

## Running locally

No build step. Clone and open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

Add `?preview` to the URL to skip the login screen and go straight to the desktop.

## What is real and what is not

Honest labelling throughout, because a convincing fake is worse than a plain gap.

**Real:**
- Window management, dragging, maximizing, tiling, cascading
- The virtual filesystem — Bot 03's writes persist for the session
- Terminal commands, Notepad, Calculator, Paint, File Explorer
- All appearance controls from Bot 02
- The galaxy background, its starfield and animation loop
- The 3D icon tiles and their hover/press states

**Simulated:**
- The OS itself is a web page, not a real operating system
- The terminal works on the virtual filesystem, not your disk
- The browser app shows a placeholder iframe

**Not connected:**
- No LLM. The agents run a local command engine, not a model.
- No E2B sandbox. There is no API key and no live cloud sandbox behind this — the `e2b-desktop` calls in the trace are labels, not network requests.
- No desktop mouse control — the agents drive this page, not your Mac.

## Built with

Plain HTML, CSS, and JavaScript in a single file. No frameworks, no bundler, no package install. The wallpaper is a local JPEG; the background is drawn on a canvas at runtime.

---

Built by **AIGoOK**, with you.
