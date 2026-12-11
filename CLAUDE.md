# ASCII Animator: project notes for Claude

Read this first. It says what the tool is, where everything lives and how to work on it.

## What it is
ASCII Animator is a single-file web app that turns images or video into animated ASCII art. It exports PNG, GIF, video and SVG frames.

- **Sizes:** Desktop (1512×982) and Mobile (402×874) presets, or custom dimensions. "On resize: Fit / Crop" controls whether a size change rescales or crops the picture.
- **Characters:** a character ramp with your own characters, **One Character** mode (each character shows or it doesn't), or your own **SVG as the character**.
- **Type:** Suisse Intl, made into a monospace version and embedded in the file. Fonts that are already monospace are left alone.
- **Input:** several images with per-image scale and position, transitions (including a diagonal wipe), video input, flicker and threshold animation for stills, and animated scale with in and out points.
- **Presets:** named by you, and they save every setting, dimensions included.
- **Exports:** PNG, GIF, video (no length cap) and SVG frames as a zip. Very large exports are capped to a safe size so the browser doesn't crash. On iPhone, saving to Photos goes through the share sheet.

## Where things are (on Ivan's Mac)
- **This folder is the source of truth:** `~/Library/CloudStorage/Dropbox/_GEDDI GOODS/web apps/Code/gg-ascii-app`
  - `index.html` is the app (last known version **v1.0.22**). Edit it directly, and keep the name `index.html`.
  - `.gitignore` keeps `.DS_Store` out of git.
- **Git:** linked to `https://github.com/geddi-goods/ascii-app`, branch `main`. The repo's last commit (2026-11-27) holds an older version. The newer file was copied in on 2026-12-11 and needs committing and pushing.
- **Deploy:** not on Vercel yet. Import the repo in Vercel (Framework "Other", no build command), then record the live URL here. It was on Netlify before.
- **Old project files:** `Dropbox/_CLAUDE/Old projects/1 ASCII animation web app builder` (`summary.md`, `transcript.md`).

## How to work here
- Keep it one self-contained file: no build step, no extra JS/CSS files.
- Bump the version number shown under the title with each change.
- Syntax-check the script after an edit, and render the page to test it if you can.
- After a change, say what changed and remind Ivan to commit and push in GitHub Desktop (leave `.DS_Store` unticked). Don't commit or push unless he asks.
