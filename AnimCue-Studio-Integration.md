# AnimCue Studio Integration

[简体中文](AnimCue-Studio-Integration-zh)

**PAL Bend Player Tools** (`0.4.2+`) and **[AnimCue Studio](https://github.com/kltyton/AnimCue-Studio)** automatically detect each other at startup and expose a live runtime bridge (`window.PalBendPlayerToolsAPI`).

![PAL Bend Player Tools co-installed with AnimCue Studio](https://raw.githubusercontent.com/kltyton/Pal-bend-player-tools/main/docs/images/animcue-coop.png)

## What Co-Installation Unlocks

1. **Add Bendable Players Directly to Multi-Actor Scenes**: In AnimCue Studio's **+ Add Actor** menu, you can spawn either a **PAL Standard Player** or a **PAL DragonCore Player** as any participant in a multi-actor scene (`animcue_scene`).
2. **Strict 3-Axis MoreRotation Interop**: When AnimCue Studio exports a multi-actor `.animation.json`, all `*_bend` helper bones on PAL participants are converted through PAL's interop API into strict 3-axis AnimCue `bend` vectors — and re-imported cleanly back onto helper bones on round-trip.
3. **Import Existing Emotes onto Specific Actors**: Import any `.emote.json` / PAL animation onto a single participant inside an AnimCue multi-actor scene without disturbing other actors or the scene camera.
4. **Live Status Indicator**: AnimCue Studio's sidebar footer shows a green `PAL 0.4.2` bridge status indicator whenever both plugins are loaded (in either load order).
