---
title: Snowball Rave – working notes for Claude
project: snowball-rave
type: instructions
updated: 2026-12-20
---

# Snowball Rave – working notes

## What this is
A browser game in one self-contained file, `index.html` (canvas graphics, Web Audio synth music, no build step, no libraries). Live at https://wovjip.github.io/snowball-rave/ via GitHub Pages from `main`.

## Workflow (agreed with the owner)
1. All changes go to the **`dev`** branch first. `dev` is not live.
2. The owner tests the new version (e.g. in the private claude.ai artifact "Snowball Rave").
3. Only after the owner's explicit **yes** is `dev` merged into **`main`**, which makes it live within about a minute.
4. Ask before every action that creates, changes or publishes something; pushing to `main` always needs its own confirmation.

## Conventions
- The game stays a single file named `index.html` (versions are tracked by Git, not by file names).
- UI texts live in the `T` object: German is the default, English is the switch. Add every new text in both languages.
- Music styles live in the `STYLES` object (Techno 1–4); a new style is one copied and adjusted block.
- Anonymous GoatCounter events use the path prefix `snowball-`; no cookies, no personal data.
- Commit as `wovjip <wovjip@users.noreply.github.com>`; never use a private e-mail address.
- Licence: MIT, copyright holder "wovjip".
