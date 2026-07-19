# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository contents

This repository is a font asset drop, not a software project. It currently contains a single file:

- `SF Distant Galaxy.ttf` — a TrueType font.

There is no source code, build system, package manifest, test suite, linter, CI config, or README in this repository. Do not assume Node/Python/etc. tooling exists here — there is nothing to install, build, lint, or run.

## Font details (read from the file's `name` and `cmap` tables)

- Family/full name: `SF Distant Galaxy`, style `Regular`, version `2.5`, PostScript name `SFDistantGalaxy`.
- Credit string embedded in the font: "Created by ShyWedge, 1999. (http://welcome.to/ShyFonts)".
- 188 glyphs, 187 mapped Unicode characters, 1200 units per em.
- Character coverage is Basic Latin + Latin-1 Supplement punctuation/symbols and a handful of Latin Extended-A/general punctuation characters (e.g. curly quotes, ellipsis, en/em dashes, trademark sign). No support for non-Latin scripts, and no embedded license text (`name` ID 13/14) or copyright notice beyond the credit string above.

## Working in this repository

Because there's no code, typical tasks here are things like:

- Inspecting or validating the font (e.g. with `fontTools`: `pip install fonttools` then `python3 -c "from fontTools.ttLib import TTFont; TTFont('SF Distant Galaxy.ttf')"`, or the `ttx` CLI to dump/edit the font as XML).
- Adding, replacing, or renaming font files.
- Adding documentation (README, license) if the user requests it — none currently exists, so don't assume licensing terms; ask or use the embedded credit string verbatim if asked to surface it.

If the repository grows to include actual source code, build tooling, or docs, this file should be updated to reflect the real commands and architecture at that point rather than guessing them in advance.
