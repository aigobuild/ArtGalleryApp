# AIGOBUILD OS — The Agent Operating System

A browser-based desktop OS with a three-agent chat layer. No backend, no build step, no dependencies.

**Live app:** https://aigobuild.github.io/ArtGalleryApp/

![AIGOBUILD OS desktop](screenshot.png)

## What this is

A self-contained desktop simulator that runs entirely in the browser. On top of the desktop shell sits a chat layer with three local agents that control the OS:

| Agent | Colour | Controls |
|---|---|---|
| **Main · Orchestrator** | coral | Routes a brief to the right agent, or to the computer |
| **Bot 01 · Computer** | green | Windows: open, close, focus, maximize, tile, cascade, terminal |
| **Bot 02 · Designer** | blue | Wallpaper, accent theme, icon layout, panel transparency |
| **Bot 03 · Files** | amber | The virtual `OS.fs` filesystem: list, read, write, rename, delete |

The desktop has 14 app icons (File Explorer, Browser, Notepad, Terminal, Calculator, Paint, Settings, About, plus portfolio folders), a live animated galaxy background, floatable agent panels, and a BIOS-style boot sequence into an AIGOBUILD wordmark.

## Try it

Type into the green Bot 01 panel:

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

Into the amber Bot 03 panel — these genuinely write to the virtual filesystem:

```
ls Documents
write plan.txt launch thursday
cat plan.txt
mkdir Projects
```

Or type a brief into the center Main panel and it routes automatically:

```
open example.com
set up a design workspace
list my files
```

Add `?preview` to the URL to skip the login screen.

## What is real and what is not

**Real:** window management, the virtual filesystem (writes persist for the session), terminal commands, the bundled apps, appearance controls, and the animated galaxy background.

**Simulated:** the OS is a web page, the terminal works on the virtual filesystem, and the browser app shows a placeholder iframe.

**Not connected:** no LLM — the agents run a local command engine. The hosted demo has no sandbox; GitHub Pages serves static files only. There is no desktop mouse control — the agents drive this page, not your Mac.

## Run locally

No build step. Clone and open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Built with

Plain HTML, CSS, and JavaScript in a single file. No frameworks, no bundler, no package install. The background is drawn on a canvas at runtime.

---

Built by **AIGOBUILD**, with you.
