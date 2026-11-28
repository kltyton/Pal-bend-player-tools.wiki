# Import, Export & MoreRotation

[简体中文](Import-Export-and-MoreRotation-zh)

## Supported Animation Formats

- **PAL Animation JSON** (`*.animation.json` / PAL 1.2.5+mc.26.2 metadata)
- **Emotecraft JSON** (`*.emote.json` / `*.json`)
- **KosmX Blender 5.2+ Export JSON** (animation-local `model`/`parents`, `loopTick`, `pal.disabled`, per-axis Bezier handles)
- **Blockbench Bedrock Animation JSON** (`player_model.geo` helper-bend format)

## Vanilla PAL vs MoreRotation (3-Axis)

| Mode | Data Representation | When Used |
| --- | --- | --- |
| **PAL Vanilla** | Scalar `bend` + `bendDirection` per limb | Only X-axis bend is keyed on `*_bend` helper bones |
| **MoreRotation (3-Axis)** | Full `[x, y, z]` bend vector per limb | Y or Z rotation is also keyed on `*_bend` helper bones, or exported for AnimCue / MoreRotation runtimes |

## Round-Trip Fidelity Guarantees

- **Per-Axis Bezier Handles**: Incoming and outgoing value offsets and time offsets (seconds) are preserved per axis across import and export.
- **Hierarchy Conversion**: When importing an animation whose source rig hierarchy differs from the active project, curved tracks are sampled cleanly at **60 samples/sec** before conversion so invalid handles are never copied across incompatible channels.
- **Loop Return Time (`loopTick`) & PAL Metadata**: Surviving loop return timestamps, `pal.disabled` per-axis tracks, and animation-local `model` / `parents` definitions round-trip cleanly.
- **Custom Extra Bones**: Animations containing custom bones not present on the current player model keep their animation tracks intact without fabricating unwanted geometry.
