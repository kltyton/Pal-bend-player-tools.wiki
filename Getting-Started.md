# Getting Started

[简体中文](Getting-Started-zh)

## 1. Installation

### From Blockbench Plugin Store
1. Open **Blockbench** (Desktop or Web).
2. Open **File → Plugins → Available** and search for **PAL Bend Player Tools**.
3. Click **Install**.

### From Source / Release File
1. Download [`pal_bend_player_tools.js`](https://github.com/kltyton/Pal-bend-player-tools/blob/main/pal_bend_player_tools.js).
2. In Blockbench, go to **File → Plugins → Load Plugin from File** and pick `pal_bend_player_tools.js`.

## 2. Create Your First Player Project

1. Locate the **PAL Player** panel in the right sidebar (it automatically adapts its language to English / Simplified Chinese / Traditional Chinese).
2. Click **+ New** and choose:
   - **Standard PAL Player** (`player_model.geo`) — standard PAL hierarchy with `*_bend` helper bones.
   - **DragonCore Player** (`player_model_dragoncore.geo.json`) — `root > Body_Lower > Body > *_Lower` hierarchy.
3. Click **Load Skin** to apply any standard 64×64 Minecraft player skin PNG.

![PAL Player Panel and Pose Workflow](https://raw.githubusercontent.com/kltyton/Pal-bend-player-tools/main/docs/images/pal-player-panel.png)

## 3. Posing and Animating

1. Switch to **Animate** mode and create a new animation.
2. Click any body segment or bend joint dot on the interactive body diagram in the **PAL Player** panel:
   - Clicking a limb selects the upper bone (`right_arm`, `left_leg`, etc.).
   - Clicking an elbow/knee/waist joint dot selects the corresponding bend helper bone (`right_arm_bend`, `Right_Arm_Lower`, etc.).
3. Use the panel buttons to speed up blocking:
   - **Mirror L↔R**: Mirrors pose across the sagittal plane (automatically flipping Y/Z rotations, X positions, and Bezier value handles).
   - **Reset Bone**: Resets the selected bone's transforms at the current frame.
   - **Reset Pose**: Resets all player bones at the current frame.
4. Click **Export** to save PAL JSON or Emotecraft `.emote.json`.
