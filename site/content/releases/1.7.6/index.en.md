---
title: "Deltaplan 1.7.6"
date: 2026-12-14
description: "Engine updated to Godot 4.8; the game and physics are the same."
---

# Deltaplan 1.7.6 — Godot 4.8

14.12.2026 · [Download on itch.io](https://thegriglat.itch.io/deltaplan)

## What's new
- **Engine updated: Godot 4.7.2 → 4.8** (Linux and Windows). Physics, wind and controls are unchanged: the test run on 4.8 gives the same results as on 4.7.2, except two tests adjusted to the new version. The build gets into the air with a ready wind field.
- **Rust wind library** now loads engine functions lazily: Godot 4.8 removed one editor method, and without this the library crashed while loading in the editor.

## Known issues
- Godot 4.8 adds a fullscreen toggle on Alt+Enter; not checked in the game.
- The Windows build is built, but only the Linux build was run.
- No macOS build: the Rust wind library does not build for macOS yet, Mac stays on 1.6.1.

[itch.io devlog text](/site/content/releases/1.7.6/devlog.txt)
