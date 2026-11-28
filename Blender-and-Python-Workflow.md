# Blender & Python Workflow

[简体中文](Blender-and-Python-Workflow-zh)

Beyond the Blockbench plugin, this repository maintains both an up-to-date Blender export pipeline and zero-dependency Python CLI converters for batch automation.

## 1. Blender 5.2+ Upstream Snapshot (`blender/`)

The [`blender/`](https://github.com/kltyton/Pal-bend-player-tools/tree/main/blender) directory contains an unmodified snapshot of [KosmX/emotes (`dev/blender`)](https://github.com/KosmX/emotes/tree/4f7d946ef537cf75ab54f021f140bc75456c89d2/blender) targeting **Blender 5.2+** and **PAL 1.2.5+mc.26.2+**:

- `blender/emote_creator.blend` — official player rig project.
- `blender/export.py` & `blender/export_functions/` — upstream exporter outputting PAL metadata, `loopTick`, animation-local `model`/`parents`, and icon data.
- `blender/UPSTREAM.md` — exact upstream commit hash, validation notes, and GPL-3.0 license boundary.

Import the exported JSON directly into Blockbench via **PAL → Import Animation** (or **File → Import**).

### Legacy Blender Files (`blender/legacy/`)

Older workflows are preserved under [`blender/legacy/`](https://github.com/kltyton/Pal-bend-player-tools/tree/main/blender/legacy):
- `blender/legacy/emote_creator_bend_item_scale.blend`
- `blender/legacy/emote_blender_exporter_legacy.py`

## 2. Standalone Python CLI Converters (`scripts/`)

All scripts require only Python 3.8+ standard library (`scripts/pal_source_lib.py` is shared by the CLIs):

```bash
# 1. Convert PAL / Emotecraft JSON -> Blockbench player_model.geo animation JSON
python scripts/emote_to_animations.py input.emote.json -o output.animation.json

# 2. Convert Blockbench player_model.geo animation JSON -> PAL emote JSON
python scripts/animations_to_emote.py input.animation.json -o output.emote.json

# 3. Convert traditional helper-bend tracks -> PAL bend tracks
python scripts/traditional_bend_to_pal_bend.py input.animation.json -o output_pal.animation.json
```

Pass `--help` to any script to inspect sign-convention flags (`--helper-sign`), model format overrides (`--model-format`), and batch options.
