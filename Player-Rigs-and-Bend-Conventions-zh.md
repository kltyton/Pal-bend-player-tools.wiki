# 玩家骨骼与弯曲约定

[English](Player-Rigs-and-Bend-Conventions)

PAL Bend Player Tools 内置两套开箱即用的基岩玩家骨架预设（对应参考文件同步存放在仓库 `models/` 目录中，便于直接查阅或配合命令行工具使用）：

## 1. 标准 PAL 骨骼（`models/player_model.geo.json`）

| 部位 | 主骨骼名称 | 弯曲辅助骨骼 |
| --- | --- | --- |
| 躯干 | `torso` | `torso_bend` |
| 头部 | `head` | — |
| 右臂 | `right_arm` | `right_arm_bend` |
| 左臂 | `left_arm` | `left_arm_bend` |
| 右腿 | `right_leg` | `right_leg_bend` |
| 左腿 | `left_leg` | `left_leg_bend` |

- 仅旋转 `*_bend` 的 **X 轴** 对应 **PAL 原版** 单轴弯曲。
- 同时使用 `*_bend` 的 **X / Y / Z 三轴旋转** 时，导出将启用 **MoreRotation 三轴弯曲**，面板底栏状态徽标也会自动切换提示（`PAL 原版` / `MoreRotation (三轴)`）。

## 2. 龙核玩家模型版（`models/player_model_dragoncore.geo.json`）

![龙核玩家模型版骨骼示意图](https://raw.githubusercontent.com/kltyton/Pal-bend-player-tools/main/docs/images/dragoncore-rig.png)

| 部位 | 龙核主骨骼 | 龙核下段 / 弯曲骨骼 |
| --- | --- | --- |
| 根骨 / 下半身 | `root` → `Body_Lower` | `Body`（上半身弯曲） |
| 头部 | `Head` | — |
| 右臂 | `Right_Arm` | `Right_Arm_Lower`（含子骨 `Right_Hand`） |
| 左臂 | `Left_Arm` | `Left_Arm_Lower`（含子骨 `Left_Hand`） |
| 右腿 | `Right_Leg` | `Right_Leg_Lower` |
| 左腿 | `Left_Leg` | `Left_Leg_Lower` |

- 插件会自动识别当前打开工程属于 **标准 PAL** 还是 **龙核版**，面板人体示意图自动映射到对应骨骼，并在导入/导出时自动完成层级与弯曲数值换算。
- 如需获取内置几何体文件，随时可在菜单中执行 **PAL：导出内置 player_model.geo.json**。
