---
name: human-handoff
description: Build an HTML handoff page of the current work for human review (evidence, file paths, per-item comment boxes, copy-all button) and reply with a clickable file:// link. Use when the user says "handoff" or invokes this skill; needs no extra input.
---

# Human handoff

On invocation, build the page from the current session's work right away. Do not ask questions: if scope is unclear, cover everything done in this session.

## Where
`<repo root>/handoffs/<YYYY-MM-DD>-<slug>/index.html` (no repo: `~/handoffs/...`). Put media in `media/` next to it, linked by relative paths, so the folder is self-contained. Update the page in place on later rounds.

## What goes in
1. **Summary**: what was asked, what was done, current state (done / partial / blocked), in 3–5 lines.
2. **One section per item** (feature, fix, card, file group). Each has: what changed and why; **absolute paths** of changed files as `file://` links (see below); evidence actually observed: screenshots/renders, tables of measured numbers, test command + result; how to reproduce or run it.
3. **Not done / not verified**: open risks, assumptions, untested parts.
4. **A comment box per section** plus one for overall, and a fixed "Copy all comments" bar. Start from `template.html` in this skill folder (inline CSS/JS, comments kept in localStorage, clipboard fallback). Set a unique storage key per page.

Rules: only show evidence you actually produced; label inferences. No external CDNs. Images must load from the page folder.

## Formats
- **Anything that moves or is interacted with** (animation, turntable, UI flow, hover/click, before→after transition): show it as video, as an animated **GIF** in a plain `<img>`. It autoplays and loops from `file://`. Prefer one GIF over a strip of stills. Keep it ≤10 s, ≤800 px wide, 10–15 fps, under ~5 MB; capture only the region that changes.
  - From a clip: `ffmpeg -i in.mp4 -vf "fps=12,scale=720:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" -loop 0 out.gif`
  - From frames: same, with `-framerate 12 -i frame_%03d.png` as input.
- **Static result**: PNG for UI, renders and sharp edges; JPEG for photo-like images. Show before/after side by side at the same size and crop.
- **Numbers**: a table (measured vs target, with units), not prose.
- **Logs/test output**: `<pre>` with the command and only the relevant lines.

## Links (always full path, clickable, opens in a browser)
Get the absolute path (`realpath`), then:
- WSL (`$WSL_DISTRO_NAME` set): print **both** forms, each on its own line:
  - `file://///wsl.localhost/$WSL_DISTRO_NAME/<abs path without leading />` (exactly five slashes after `file:`; the browser-openable form)
  - `\\wsl.localhost\$WSL_DISTRO_NAME\<abs path with backslashes>` (UNC; pastes into Explorer or the browser bar)

  Example for `/home/me/repo/handoffs/2026-11-26-x/index.html` on distro `Ubuntu`:
  ```
  file://///wsl.localhost/Ubuntu/home/me/repo/handoffs/2026-11-26-x/index.html
  \\wsl.localhost\Ubuntu\home\me\repo\handoffs\2026-11-26-x\index.html
  ```
- Linux/macOS: `file://<abs path>`
- Windows: `file:///C:/<path with forward slashes>`

Never print a bare relative path, `/home/...` path, `file:///home/...`, or `file://wsl.localhost/...` (two slashes) on WSL: Windows browsers cannot open them. Expand `$WSL_DISTRO_NAME` to its real value; never leave the variable in output. Use the `file://///wsl.localhost/...` form for file links inside the page.

## Verify, then reply
If a browser tool is available, open the page and check that images load, there are no console errors, and copying works.

The reply MUST always contain the clickable link, even on later rounds or when the page only changed slightly. Put it first, on its own line, outside code blocks so it stays clickable (on WSL: both lines above). Then a 2–4 line summary of what the page covers.
