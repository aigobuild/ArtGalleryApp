# QwenOS — built on E2B

A browser-based desktop OS with a three-agent chat layer, wearing E2B's black-and-coral brand. No backend, no build step, no dependencies.

**Live app:** https://aigobuild.github.io/ArtGalleryApp/

> Built by an E2B team member as a demo of what an agent-controlled desktop looks like.
> The E2B branding is representation, not integration — **there is no E2B API key or live sandbox behind this.** See [What is real and what is not](#what-is-real-and-what-is-not).

---

## What this is

QwenOS is a self-contained desktop simulator that runs entirely in the browser. On top of the stock desktop shell sits a chat layer with three local agents that actually control the OS:

| Agent | Colour | Controls |
|---|---|---|
| **Main · Orchestrator** | violet | Takes one brief and routes it to the right agent |
| **Bot 01 · Computer** | green | Windows: open, close, focus, maximize, tile, cascade, terminal |
| **Bot 02 · Designer** | blue | Wallpaper, accent theme, icon layout, panel transparency |
| **Bot 03 · Files** | amber | The real `OS.fs` filesystem: list, read, write, rename, delete |

The main panel is 600×128 px and centered, modelled on Arthur's Physics Box. The three agent panels sit compactly on the left and right edges, clear of the icon row.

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

Then into the center Main panel — this routes automatically:

```
set up a design workspace
list my files
theme green
```

## The desktop

Fourteen icons across the top: the eight stock apps (File Explorer, Browser, Notepad, Terminal, Calculator, Paint, Settings, About) plus six overflow folders for the wider portfolio builds.

The login screen carries an animated emotion background and no chat panels — the agents only appear once the desktop is unlocked.

## What is real and what is not

Honest labelling throughout, because a convincing fake is worse than a plain gap.

**Real:**
- Window management, dragging, maximizing, tiling, cascading
- The virtual filesystem — Bot 03's writes persist for the session
- Terminal commands, Notepad, Calculator, Paint, File Explorer
- All appearance controls from Bot 02

**Simulated:**
- The OS itself is a web page, not a real operating system
- The terminal works on the virtual filesystem, not your disk
- The browser app shows a placeholder iframe

**Not connected:**
- No LLM. The agents run a local command engine, not a model.
- No E2B sandbox. There is no API key and no live cloud sandbox behind this.
- No desktop mouse control — the agents drive this page, not your Mac.

## The background

The desktop sits on E2B's identity: a black base with a slow coral glow, and a large outlined **e2b** wordmark behind everything. It's rendered in pure CSS — no image asset, no external request.

- Wordmark: oversized, `-webkit-text-stroke` in coral at 20% opacity, so it reads as depth rather than decoration
- Glow: three soft radial gradients drifting on a 20-second cycle
- Panels: dark glass at 62% opacity with a 26px blur, so the brand shows through without tinting the UI pink
- Corner watermark: `e2b · the agent cloud` at 34% opacity

Nothing is layered above app content. The wordmark is `pointer-events: none` and sits at `z-index: 0`, below every window.

## Running locally

No build step. Clone and open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

Add `?preview` to the URL to skip the login screen and go straight to the desktop.

## Built with

Plain HTML, CSS, and JavaScript in a single file. No frameworks, no bundler, no package install. The wallpaper is a local JPEG.

---

Built by **AIGoOK**, with you.
