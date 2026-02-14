# Modifications to Breakout 71

This repository is a fork of [Breakout 71](https://gitlab.com/lecarore/breakout71)
by Léo Music (lecarore), used as a testbed for the
[RSN Game QA](https://github.com/Roboter-Schlafen-Nicht/rsn-game-qa) platform.

## License

The original work is licensed under the **GNU Affero General Public License v3.0**
(AGPL-3.0). All modifications in this repository are also released under the
same license, in compliance with the AGPL-3.0 terms.

## Upstream

- **Original repository:** https://gitlab.com/lecarore/breakout71
- **Git remote `upstream`:** tracks the original GitLab repository

## Changes

### Initial fork (2026-02-14)

- Added this `MODIFICATIONS.md` file (AGPL compliance — documenting changes)
- No source code modifications yet

### Planned modifications

- **Error injection system** (`src/rsn-bugs/`): Feature-flagged bug injection
  for QA testing, toggled via URL parameters (e.g. `?rsn_bugs=visual-glitch,score-anomaly`).
  This will introduce controlled defects (visual glitches, score anomalies,
  performance degradation, stuck states) that the RSN platform's oracle system
  is designed to detect.
- All injected bugs will be strictly opt-in and disabled by default.
