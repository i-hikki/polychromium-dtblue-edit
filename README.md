<div align="center">

# POLYCHROMIUM [DT blue] edit

A modified version of **POLYCHROMIUM** (variant **[DT blue]**) by **fry_** for osu!.
Simpler slider visuals, crisp rounded hit-circle numbers, a neutral results panel and a fixed
song-select button row.

[![](https://img.shields.io/discord/1224048331685101588?logo=discord&logoColor=white&label=Discord&color=5865F2&style=flat-square)](https://discord.gg/nYNDTSVZZG)

</div>

> **Unofficial edit.** All original artwork belongs to its creators. See [Credits](#credits).

## Showcase

<p align="center">
  <img src="docs/showcase/01-slider-ball.png" width="640" alt="Slider ball"><br>
  <sub>Slider ball: simple round ball instead of the emblem</sub>
</p>

<p align="center">
  <img src="docs/showcase/02-follow-circle.png" width="640" alt="Slider follow circle"><br>
  <sub>Follow circle: thin ring around the ball with a small cyan star in the centre</sub>
</p>

<p align="center">
  <img src="docs/showcase/03-hit-numbers.png" width="640" alt="Hit circle numbers"><br>
  <sub>Hit circle numbers: rounded digits, sharp at any circle size</sub>
</p>

<p align="center">
  <img src="docs/showcase/04-ranking-panel.png" width="640" alt="Results screen panel"><br>
  <sub>Results panel: graphite grey instead of rainbow</sub>
</p>

<p align="center">
  <img src="docs/showcase/05-song-select-buttons.png" width="640" alt="Song select buttons"><br>
  <sub>Song select: Mode button is visible without hovering, like Mods / Option / Random</sub>
</p>

## What's changed

| Element | Original | This edit |
| --- | --- | --- |
| **Slider ball** (`sliderb`) | Emblem / wing shape | Plain round ball: thin white ring (4 px, 8 px `@2x`) with a translucent fill, 88 px, fits inside the slider body |
| **Follow circle** (`sliderfollowcircle`) | Star glow only | Thin 250 px ring (500 px `@2x`) with a small cyan star (68 px) in the middle |
| **Hit circle numbers** (`hit-0` to `hit-9`) | The same star image for every digit | Real digits in a rounded font, 28 px tall, with `@2x` versions. Moved to `number/hit_num/`, `HitCirclePrefix` updated, `HitCircleOverlap` set to 25 |
| **Results panel** (`ranking-panel`) | Rainbow artwork | Graphite grey, same layout and text (`@2x` too) |
| **Mode button** (`selection-mode`) | Hidden until the cursor comes near it | Always visible, with a dim idle state like the other three buttons (`@2x` too) |

Everything else (sounds, rank images, mod icons, cursor, spinner, hit animations, ...) is untouched.

## Download

Get the latest `.osk` (`POLYCHROMIUM-DT-blue-edit-v1.0.0.osk`) from the **[Releases](../../releases/latest)** page.

### Install

- **osu!lazer:** double-click the `.osk`, or drag it onto the game window. Then pick it in *Settings → Skin*.
- **osu!stable:** double-click the `.osk` and osu! imports it. Then pick it in *Options → Skin*.

Made for **osu!standard**. Elements of the other game modes were not modified.

## Credits

- **Original skin: POLYCHROMIUM [DT blue]** by **fry_**
  - osu! profile: [fry_](https://osu.ppy.sh/users/38406463)
  - Original download: [Mega](https://mega.nz/file/BRkFBYRa#cXg7YAkJ-71VYpye_67OWz6A7pUnZclsgWXwsUIol3A)
- Hit circle digits are rendered from **Quicksand** (Bold) by The Quicksand Project Authors,
  licensed under the [SIL Open Font License 1.1](https://openfontlicense.org/). The font itself is not distributed.

This is a fan edit and is not affiliated with or endorsed by the original creators. If you are one of
them and want something changed or removed, please open an issue.

## License

The repository contents (documentation and my own modifications) are released under the [MIT License](LICENSE).
The original skin artwork and sounds remain the property of their respective creators and are **not**
covered by this license.
