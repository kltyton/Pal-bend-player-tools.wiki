# Player Rigs & Bend Conventions

[简体中文](Player-Rigs-and-Bend-Conventions-zh)

PAL Bend Player Tools bundles two ready-to-use Bedrock player rigs (also stored in `models/` for standalone inspection or CLI workflows):

## 1. Standard PAL Rig (`models/player_model.geo.json`)

| Body Part | Primary Bone | Bend Helper Bone |
| --- | --- | --- |
| Torso | `torso` | `torso_bend` |
| Head | `head` | — |
| Right Arm | `right_arm` | `right_arm_bend` |
| Left Arm | `left_arm` | `left_arm_bend` |
| Right Leg | `right_leg` | `right_leg_bend` |
| Left Leg | `left_leg` | `left_leg_bend` |

- Rotating `*_bend` along the **X axis** authors standard PAL single-axis bend.
- Rotating `*_bend` along **X, Y, and Z** authors full **MoreRotation** 3-axis bends (the footer badge automatically reflects `PAL Vanilla` vs `MoreRotation (3-Axis)`).

## 2. DragonCore Player Rig (`models/player_model_dragoncore.geo.json`)

![DragonCore Player Rig in Blockbench](https://raw.githubusercontent.com/kltyton/Pal-bend-player-tools/main/docs/images/dragoncore-rig.png)

| Body Part | DragonCore Primary Bone | DragonCore Lower / Bend Bone |
| --- | --- | --- |
| Root / Lower Body | `root` → `Body_Lower` | `Body` (upper torso bend) |
| Head | `Head` | — |
| Right Arm | `Right_Arm` | `Right_Arm_Lower` (`Right_Hand` child) |
| Left Arm | `Left_Arm` | `Left_Arm_Lower` (`Left_Hand` child) |
| Right Leg | `Right_Leg` | `Right_Leg_Lower` |
| Left Leg | `Left_Leg` | `Left_Leg_Lower` |

- The plugin automatically detects whether the active project uses the **Standard PAL** or **DragonCore** rig, maps the interactive body diagram accordingly, and converts lower-limb rotations cleanly to and from PAL bend tracks on export/import.
- You can export the bundled `player_model.geo.json` at any time via **PAL: Export Bundled player_model.geo.json**.
