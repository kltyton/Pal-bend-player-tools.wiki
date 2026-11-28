# 导入导出与 MoreRotation 三轴弯曲

[English](Import-Export-and-MoreRotation)

## 支持的动画格式

- **PAL 动画 JSON**（`*.animation.json`，支持 PAL 1.2.5+mc.26.2 扩展元数据）
- **Emotecraft 动画 JSON**（`*.emote.json` / `*.json`）
- **KosmX Blender 5.2+ 导出 JSON**（完整保留动画局部 `model`/`parents`、`loopTick`、`pal.disabled` 与各轴贝塞尔手柄）
- **Blockbench 基岩动画 JSON**（`player_model.geo` 辅助弯曲格式）

## PAL 原版弯曲 vs MoreRotation（三轴弯曲）

| 模式 | 导出数据结构 | 触发条件 |
| --- | --- | --- |
| **PAL 原版** | 单轴标量 `bend` + `bendDirection` | 辅助弯曲骨仅在 X 轴有关键帧 |
| **MoreRotation（三轴）** | 完整三轴向量 `[x, y, z]` | 辅助弯曲骨同时使用了 Y 或 Z 轴旋转，或面向 AnimCue / MoreRotation 运行端导出 |

## 双向往返保真机制

- **逐轴贝塞尔曲线手柄**：导入导出过程中逐轴保留入/出值偏移与时间偏移（单位：秒），不互相覆盖。
- **跨骨架层级采样**：当源动画的骨骼层级与当前工程不一致时，插件先以 **60 Hz** 对曲线轨道进行采样后再转换，避免把失效手柄复制到其他通道。
- **循环回跳与 PAL 元数据**：完整保留 `loopTick`（循环回跳点）、`pal.disabled` 分轴禁用轨道以及动画局部 `model`/`parents` 覆写。
- **自定义附加骨骼**：导入包含额外自定义骨骼的动画时，其轨道会被安全保留，不会强行给玩家模型生成多余方块。
