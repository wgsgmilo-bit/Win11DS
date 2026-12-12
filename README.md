# Win11DS

A Windows 11-style desktop and a text-first web browser for the Nintendo 3DS. Built from scratch with libctru and a software RGB565 renderer.

## Download

[Download Win11DS v1.0.0](https://github.com/wgsgmilo-bit/Win11DS/releases/latest)

| File | Use |
|---|---|
| `Win11DS.cia` | Install with FBI (recommended) |
| `Win11DS.3dsx` + `Win11DS.smdh` | Homebrew Launcher |
| `Win11DS-1.0.0-source.zip` | Full source code |

## Install

### CIA

1. Copy `Win11DS.cia` to the SD card.
2. Install it with **FBI** or another CIA installer.
3. Launch **Win11DS** from the HOME Menu.

This needs custom firmware (Luma3DS or equivalent). The CIA installs to the SD card with a homebrew title ID.

### 3DSX

1. Copy `Win11DS.3dsx` and `Win11DS.smdh` to `/3ds/` on the SD card.
2. Launch **Win11DS** from the Homebrew Launcher.

Wi-Fi is only needed for the browser. Settings, notes and painted images live in `/3ds/Win11DS/`.

## Features

- Top screen: desktop, windows, taskbar, Start menu, quick settings, calendar, task view, lock screen and boot screen.
- Bottom screen: live 0.8x touch view with a six-button control strip, or a full on-screen keyboard.
- Apps: Microsoft Edge, File Explorer, Notepad, Settings, Calculator, Paint, Terminal, Welcome and Photos.
- Browser with text pages, web search and GitHub search/README browsing.
- Themes, generated wallpapers, notes and Paint PNG saves.
- About 1.4 MB installed. Hard limit is 1 GB.

## Browser APIs

The browser is text-first. It does not run JavaScript.

- **Pages:** [Jina Reader](https://github.com/jina-ai/reader) turns a page into clean Markdown.
- **Web search:** DuckDuckGo Lite through Jina Reader.
- **GitHub:** the GitHub REST API for repository search and README files.

No API keys are required. Anonymous limits apply. HTTPS certificates use the bundled CA roots.

## Build

Download `Win11DS-1.0.0-source.zip` from the release, then:

```sh
export DEVKITPRO=/opt/devkitpro
export DEVKITARM=$DEVKITPRO/devkitARM

make -C 3ds -j4       # Win11DS.3dsx
make -C 3ds cia       # Win11DS.cia (needs bannertool + makerom)
```

You need devkitPro with the 3DS toolchain and portlibs (`libctru`, `libcurl`, `mbedTLS`, zlib), plus `bannertool` and `makerom` for the CIA.

## Status

v1.0.0 is built and checked in a host preview. It has **not** been run on physical 3DS hardware or an emulator yet. The screenshots in the repository are host previews.

## Credits and license

Selawik font by Microsoft (SIL OFL 1.1). stb libraries by Sean Barrett and contributors. libctru, libcurl, mbedTLS and zlib. Jina Reader, DuckDuckGo and GitHub provide the browser data.

The Win11DS source is MIT licensed. Third-party components keep their own licenses.
