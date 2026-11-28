# Troubleshooting

[简体中文](Troubleshooting-zh)

## "This project does not have the complete player_model.geo helper bones"
- The active Blockbench project is missing one or more required PAL helper bones (`torso_bend`, `right_arm_bend`, `left_arm_bend`, `right_leg_bend`, `left_leg_bend`) or their DragonCore equivalents (`Body`, `Right_Arm_Lower`, etc.).
- Create a fresh project from the **PAL Player** panel (**+ New → Standard PAL / DragonCore**) or export the bundled `models/player_model.geo.json` as your base model.

## Limb bends appear inverted after converting external animations
- Different third-party rigs use opposite X-axis sign conventions on elbow/knee helper bones.
- When converting via Python CLI (`scripts/emote_to_animations.py`, `scripts/animations_to_emote.py`, or `scripts/traditional_bend_to_pal_bend.py`), try `--helper-sign -1.0`.

## AnimCue Studio does not show the `PAL` bridge badge
- Verify **PAL Bend Player Tools** is version `0.4.2` or newer and enabled in **File → Plugins → Installed**.
- Reload Blockbench if either plugin was updated in place without restarting.

## Running Blender 5.2+ exporter fails with script security warning
- Blender disables automatic Python script execution by default. Inspect `blender/export.py` first, then run it explicitly from Blender's Text Editor (**Run Script**) rather than enabling global auto-run.
