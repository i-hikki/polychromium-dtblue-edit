# Changelog

All notable changes to this edit are listed here.

## [1.0.0] - 2026-12-31

First public release of **POLYCHROMIUM [DT blue] edit**, based on POLYCHROMIUM [DT blue] by fry_.

### Changed
- Slider ball is now a plain round ball (88 px) instead of the emblem shape.
- Slider follow circle is now a thin 250 px ring with a small cyan star in the centre.
- Hit circle numbers 0-9 are real digits (rounded font, 28 px tall) with `@2x` versions;
  files moved to `number/hit_num/`, `HitCirclePrefix` updated, `HitCircleOverlap` 50 -> 25.
- Results panel (`ranking-panel`) recoloured from rainbow to graphite grey.
- `selection-mode` is now dim when idle like the other song-select buttons.
- A little touch up on the fail-background and pause-overlay.

### Fixed
- Song-select Mode button was hidden until the cursor came near it, because `selection-mode@2x.png`
  contained an unrelated oversized image. Replaced with a proper dim idle image.

---

### Release notes template

```
## POLYCHROMIUM [DT blue] edit vX.Y.Z

Download `POLYCHROMIUM-DT-blue-edit-vX.Y.Z.osk` below and open it with osu!.

Changes: see CHANGELOG.md
Original skin by fry_: https://osu.ppy.sh/users/38406463
```
