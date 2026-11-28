# 与 AnimCue Studio 协作

[English](AnimCue-Studio-Integration)

**PAL Bend Player Tools**（`0.4.2+`）与 **[AnimCue Studio](https://github.com/kltyton/AnimCue-Studio)** 在加载后会自动发现彼此，并通过运行时接口 `window.PalBendPlayerToolsAPI` 建立实时联动（不区分先后加载顺序）。

![PAL Bend Player Tools 与 AnimCue Studio 共装联动](https://raw.githubusercontent.com/kltyton/Pal-bend-player-tools/main/docs/images/animcue-coop.png)

## 共装后解锁的能力

1. **在合拍场景中直接添加可弯曲玩家**：在 AnimCue Studio 左侧面板点击 **+ 添加角色**，可直接一键添加内置 **PAL 弯曲玩家** 或 **PAL 龙核玩家** 参与多角色演出。
2. **三轴 MoreRotation 弯曲无损转换**：AnimCue Studio 导出合拍 `.animation.json` 时，会调用 PAL 联动桥把所有玩家角色的 `*_bend` 辅助骨骼转换为运行端所需的标准三轴 `bend` 向量；反向导回合拍工程时也可无损还原到辅助弯曲骨。
3. **单角色导入既有 PAL / Emote 动作**：在多角色场景中可直接把已有的 `.emote.json` 或 PAL 动画导入到指定玩家角色身上，不影响其他角色与镜头轨道。
4. **状态实时可见**：两个插件同时启用后，AnimCue Studio 面板左下角会显示绿色的 `PAL 0.4.2` 连接状态指示灯。
