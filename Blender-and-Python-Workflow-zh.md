# Blender 与 Python 命令行工作流

[English](Blender-and-Python-Workflow)

除 Blockbench 插件本体外，本仓库同时维护着最新的 Blender 5.2+ 导出工程与零依赖 Python 命令行转换脚本，便于美术与程序进行跨软件衔接和批量转换。

## 1. Blender 5.2+ 上游快照（`blender/`）

[`blender/`](https://github.com/kltyton/Pal-bend-player-tools/tree/main/blender) 目录保存了来自 [KosmX/emotes（`dev/blender`）](https://github.com/KosmX/emotes/tree/4f7d946ef537cf75ab54f021f140bc75456c89d2/blender) 的未修改快照，适配 **Blender 5.2+** 与 **PAL 1.2.5+mc.26.2+**：

- `blender/emote_creator.blend`：官方玩家绑定工程。
- `blender/export.py` 与 `blender/export_functions/`：支持导出动画局部 `model`/`parents`、`loopTick`、PAL 元数据及图标数据的官方导出脚本。
- `blender/UPSTREAM.md`：记录上游 commit 哈希、实测版本与 GPL-3.0 许可边界。

从 Blender 导出后的 JSON 文件可直接通过 Blockbench 中的 **PAL 导入动画** 回载到标准或龙核玩家模型继续编辑。

### 旧版 Blender 资产（`blender/legacy/`）

面向旧版 Blender 流程的历史工程与脚本已统一收纳至 [`blender/legacy/`](https://github.com/kltyton/Pal-bend-player-tools/tree/main/blender/legacy)：
- `blender/legacy/emote_creator_bend_item_scale.blend`
- `blender/legacy/emote_blender_exporter_legacy.py`

## 2. 独立 Python 命令行转换脚本（`scripts/`）

以下脚本统一存放在 `scripts/` 目录中，仅依赖 Python 3.8+ 标准库（共用 `scripts/pal_source_lib.py`）：

```bash
# 1. 将 PAL / Emotecraft JSON 转为 Blockbench player_model.geo 动画 JSON
python scripts/emote_to_animations.py input.emote.json -o output.animation.json

# 2. 将 Blockbench player_model.geo 辅助弯曲动画导回 PAL emote JSON
python scripts/animations_to_emote.py input.animation.json -o output.emote.json

# 3. 将传统 helper-bend 轨道转换为 PAL bend 格式
python scripts/traditional_bend_to_pal_bend.py input.animation.json -o output_pal.animation.json
```

给任意脚本传入 `--help` 均可查看全部参数（如 `--helper-sign` 弯折符号修正、`--model-format` 强制格式选项等）。
