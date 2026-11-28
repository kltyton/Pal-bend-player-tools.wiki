# PAL Bend Player Tools 中文文档（Wiki）

[English](Home) · [项目仓库](https://github.com/kltyton/Pal-bend-player-tools) · [AnimCue Studio](https://github.com/kltyton/AnimCue-Studio) · [ParticleCue Studio](https://github.com/kltyton/ParticleCue-Studio)

欢迎查阅 **PAL Bend Player Tools** 使用文档。本插件与配套命令行脚本专为 [PlayerAnimationLib (PAL)](https://github.com/ZigytheBird/PlayerAnimationLib) 打造，支持在 Blockbench 中一站式制作、导入、导出 **PAL 原版弯曲**、**MoreRotation 三轴弯曲**、**Emotecraft**、**龙核玩家模型版** 以及 **KosmX Blender 5.2+** 玩家动画。

![Blockbench 中的 PAL 玩家面板与弯曲骨骼](https://raw.githubusercontent.com/kltyton/Pal-bend-player-tools/main/docs/images/pal-player-panel.png)

## 文档目录

1. **[快速开始](Getting-Started-zh)** — 插件安装、侧边面板介绍与制作第一段弯曲玩家动作。
2. **[玩家骨骼与弯曲约定](Player-Rigs-and-Bend-Conventions-zh)** — 标准 PAL `player_model.geo` 与龙核玩家模型版层级对比、辅助弯曲骨及符号约定。
3. **[导入导出与 MoreRotation 三轴弯曲](Import-Export-and-MoreRotation-zh)** — 单轴 `bend`/`bendDirection`、三轴向量、贝塞尔曲线手柄、`loopTick` 与自定义附加骨骼。
4. **[与 AnimCue Studio 协作](AnimCue-Studio-Integration-zh)** — 与 AnimCue Studio 共装实现多角色合拍场景与单角色 PAL 导出。
5. **[Blender 与 Python 命令行工作流](Blender-and-Python-Workflow-zh)** — KosmX Blender 5.2+ 上游工程（`blender/`）、旧版工程（`blender/legacy/`）与 `scripts/` 批量转换脚本。
6. **[常见问题排查](Troubleshooting-zh)** — 常见骨骼识别、弯折方向与导入导出问题排查。
