# 常见问题排查

[English](Troubleshooting)

## 提示「当前项目没有完整的 player_model.geo helper 骨骼」
- 说明当前打开的模型缺少标准的 PAL 弯曲辅助骨骼（`torso_bend`、`right_arm_bend`、`left_arm_bend`、`right_leg_bend`、`left_leg_bend`）或对应的龙核版骨骼（`Body`、`Right_Arm_Lower` 等）。
- 请直接点击 **PAL 玩家** 面板中的 **+ 新建** 创建标准 PAL 或龙核玩家工程，或导出内置 `models/player_model.geo.json` 作为基础模型。

## 转换外部动画后，肘部或膝盖弯曲方向相反
- 不同来源的玩家骨架在辅助弯曲骨骼的 X 轴正负号约定上可能相反。
- 使用 `scripts/` 中的 Python 命令行工具（`emote_to_animations.py` / `animations_to_emote.py` / `traditional_bend_to_pal_bend.py`）转换时，可传入 `--helper-sign -1.0` 翻转弯折符号。

## AnimCue Studio 左下角没有显示 `PAL` 联动状态灯
- 请确认已安装并启用 **PAL Bend Player Tools `0.4.2+`**（**文件 → 插件 → 已安装**）。
- 若刚刚原地替换过插件文件，重新加载或重启一次 Blockbench 即可建立桥接。

## 运行 Blender 5.2+ 导出脚本时提示安全拦截
- Blender 默认禁止打开 `.blend` 文件时自动执行内嵌脚本。请先在文本编辑器中核对 `blender/export.py`，再手动点击 **Run Script** 执行导出，无需开启全局自动执行。
