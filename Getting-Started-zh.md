# 快速开始

[English](Getting-Started)

## 1. 安装插件

### 通过 Blockbench 插件商店安装（推荐）
1. 打开 **Blockbench**（桌面端或网页端）。
2. 进入 **文件 → 插件 → 可用插件**，搜索 **PAL Bend Player Tools**。
3. 点击 **安装** 即可完成。

### 手动加载本地脚本
1. 从仓库下载 [`pal_bend_player_tools.js`](https://github.com/kltyton/Pal-bend-player-tools/blob/main/pal_bend_player_tools.js)。
2. 在 Blockbench 中点击 **文件 → 插件 → 从文件加载插件**，选择 `pal_bend_player_tools.js`。

## 2. 创建第一个玩家动画工程

1. 在右侧栏找到 **PAL 玩家** 面板（界面会自动跟随 Blockbench 切换简体中文 / 繁体中文 / English）。
2. 点击 **+ 新建**，按需选择骨架预设：
   - **标准 PAL 玩家（`player_model.geo`）**：原生 PAL 层级与 `*_bend` 辅助弯曲骨骼。
   - **龙核玩家模型版（`player_model_dragoncore.geo.json`）**：兼容龙核 `root > Body_Lower > Body > *_Lower` 层级。
3. 点击 **换皮肤** 可一键替换任意 64×64 标准 Minecraft 玩家皮肤贴图。

![PAL 玩家面板与 K 帧流程](https://raw.githubusercontent.com/kltyton/Pal-bend-player-tools/main/docs/images/pal-player-panel.png)

## 3. 摆姿势与 K 帧导出

1. 切换到 **动画模式** 并新建一条动画。
2. 直接点击 **PAL 玩家** 面板中的人体示意图：
   - 点击躯干或大臂/大腿块，快速选中主骨骼（如 `right_arm`、`left_leg`）。
   - 点击肘/膝/腰部圆点，直接选中对应的弯曲辅助骨骼（如 `right_arm_bend`、`Right_Arm_Lower`）。
3. 常用辅助按钮：
   - **镜像 L↔R**：沿矢状面一键左右镜像姿势（自动翻转 Y/Z 轴旋转、X 轴位移及贝塞尔手柄值）。
   - **归零单骨**：清除当前帧下选中骨骼的变换。
   - **归零全身**：将当前帧下全部玩家骨骼归零。
4. 完成后点击右上角 **导出**，选择 PAL 动画 JSON 或 `.emote.json` 格式即可输出。
