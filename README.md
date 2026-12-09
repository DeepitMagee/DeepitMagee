# Deepit Magee

I build small, single-user tools for my own Mac, Linux laptop, Android phone, and a small VPS on my Tailscale network. Most of them live in private repos because they're wired to my own setup, so this page is the index.

You can also find me at [deepitmagee.tech](https://deepitmagee.tech).

---

## Daily drivers

**AI Usage** · *macOS, Linux, Web — Swift, Python, JavaScript*  
Tracks AI subscription allowances, reset times, prepaid API balances (DeepSeek, OpenRouter), and token spend across machines. Built as a native macOS menu-bar app, a native GNOME/GTK4 app on Linux, and a read-only web dashboard.

**Magpie** · *Self-hosted Web / PWA — Python, SQLite, JavaScript*  
My notes, web clippings, and reading list in one place. Runs on Python's standard library, SQLite, and vanilla JavaScript with no build step, plus an MCP server so coding agents can search and pull from my notes while I write.

**Folio** · *macOS & Chrome — Rust, Tauri, TypeScript, SQLite*  
A local-first research library, Chrome web clipper, and stdio MCP server. Captures Wikipedia and web pages (including logged-in or paywalled ones) into a local SQLite library with deduplicated offline images, full-text search, passage highlights, linked notes, and Markdown folder export. Local AI agents can read and annotate the library over MCP without touching the saved source text.

**Funnel** · *macOS — Swift*  
A local batch file converter for photos, video, audio, PDFs, Markdown, and Office documents. Drop files in, pick a format, convert. Everything stays on the Mac.

**Funes** · *macOS — Swift (AppKit) & Tauri/JavaScript*  
A Ulysses-style Markdown writing app built around ordinary folders of `.md` files on disk, with no proprietary database. Started as a Tauri app and later rewritten in native AppKit sharing the same library format.

**Tailbridge** · *Android, macOS, Linux, Web — Go, SQLite, Swift, JavaScript*  
Moves files, links, and copied text between my phone and laptops over Tailscale. Send from any browser or the Android share sheet; a Go hub keeps the history while small Mac and Linux companions drop files straight into Downloads or the clipboard.

---

## Self-hosted web tools

- **Toolbox** *(Python, vanilla JS, PWA)* — A local workbench for images, screenshots, documents, and PDFs, backed by an async worker queue running ImageMagick, Ghostscript, OCRmyPDF/Tesseract, LibreOffice, and Pandoc.
- **Cloud Transcript** *(Python, PWA, MCP)* — Local CPU speech transcription and speaker diarisation with a queued background worker, 30-day audio retention, and an MCP endpoint for agents.
- **Tailport Manager** *(Python, SQLite)* — Read-only dashboard for a Tailscale node. Maps Serve and Funnel routes to local sockets and processes, probes health, and keeps 24h/7d/30d uptime history.

## Desktop & Linux utilities

- **Markdown Reader** *(macOS — Swift)* — Fast native `.md` reader and editor powered by `cmark-gfm`, with syntax highlighting, math, and Mermaid diagrams loaded only when a file uses them.
- **T3 Theme Studio** *(macOS — JavaScript)* — Standalone Mac app for building [T3 Code](https://github.com/pingdotgg/t3code) themes with live preview, contrast checks, and one-click export.
- **SpotSolo** *(macOS / Web — TypeScript)* — Lightweight music player UI for Spotify Soloist (Spotify's headless Connect client), talking directly to its local WebSocket API with no backend.
- **kbdcolor** *(Linux — Python, GTK4/libadwaita)* — Small GNOME app and CLI for setting ASUS TUF RGB keyboard lighting via the kernel's `asus-wmi` driver, replacing the keyboard-lighting part of Armoury Crate.
- **therm-linux** *(Linux — Shell)* — Plain-English power and thermal report answering three things in one screen: what the sensors say, what's drawing power now, and which processes are plausible contributors.

## Coding-agent plugins

- **opencode-plugins** *(TypeScript)* — TUI plugins for OpenCode v2 (`opencode-usage` and `opencode-metrics`).
- **dsh-plugins** *(JavaScript)* — Local plugin bundles for DeepSeek Harness (`ai-usage-plugin` for subscription/balance tracking and `thread-cost-plugin` for thread API cost estimates).
- **pi-tool-blocks** *(JavaScript)* — Configurable tool-call display for the [pi](https://pi.dev) coding agent (`summary`, `hide`, or `show` modes).

## Games & side projects

- **Cards** *(TypeScript)* — Cleanroom, phone-first multiplayer shedding card game for 2–4 friends in the browser. Open a room, share a link, pick a nickname, play.
- **Chess** *(JavaScript)* — Browser chess against a human-like Maia-3 bot set to a chosen rating.
- **Scores** *(Python, SQLite, vanilla JS)* — Private live-scores tracker for cricket, F1, football, and the NBA.
