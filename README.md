# Exam Timer & Projector Info Screen

A zero-install, single-file web app (`index.html`) for projecting a countdown timer, live exam status indicators, and Markdown instructions during a written exam.

**Live version:** A hosted version is available on GitHub Pages at [https://wilkens.github.io/exam-timer/](https://wilkens.github.io/exam-timer/).

## Quick Start

### Option 1: Open Locally (`File > Open`)
1. Open `index.html` directly in any modern browser.
2. Drag and drop an `exam.md` file anywhere onto the window (or click **Load .md**).
   - *Note:* Browsers block automatic `fetch()` to local sibling files under `file://`, so drag-and-drop or the file picker is used when opening locally.

### Option 2: Host Remotely (GitHub Pages, Course Site, or Local Web Server)
- Place `index.html` and `exam.md` in the same folder. When served over HTTP/HTTPS, `index.html` automatically loads `./exam.md` (if missing, the timer cleanly expands to full width).
- To load a specific file or remote URL, pass `?config=path/to/midterm.md` in the URL.

## Unified `exam.md` Format

Put optional settings in YAML frontmatter between `---` lines, and your exam instructions in Markdown below:

```markdown
---
title: CS 101 — Midterm Exam
duration: 90m          # Also accepts 1h30m, 01:30:00, or bare minutes (90)
theme: dark            # dark | light
instructionsTitle: Exam Instructions
instructionsWidth: 44  # Initial right-pane width % (28–72)
instructionsScale: auto # auto (fill space) or explicit scale (0.55–2.6)
indicators:
  - label: Restroom
    sub: 1 student at a time
    states:
      - { label: "OPEN", tone: "ok", icon: "check" }
      - { label: "OCCUPIED", tone: "closed", icon: "lock" }
  - label: Calculators
    states: ["Allowed", "Not Allowed"] # Shorthand automatically picks tones/icons
---

## Exam Instructions
- Write your **name and student ID** on the cover sheet.
```

Available tones: `ok`, `closed`, `warn`, `info`, `neutral`.  
Available icons: `check`, `lock`, `tray`, `ban`, `hand`, `info`, `warn`, `dot`.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Space` (double-tap) | Start / Pause timer |
| `1`–`9` | Cycle status indicator 1–9 |
| `[` / `]` | Decrease / Increase instructions text size |
| `T` | Toggle Dark Room / Bright Room theme |
| `F` | Toggle Fullscreen |
| `S` | Open Setup dialog |
| Drag divider | Resize instructions panel (double-click to reset) |
