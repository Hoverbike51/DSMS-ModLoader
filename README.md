![DragonSword Mesh Selector mod loader cover](Previews/HMV_DSMS_ModLoader_cover_b.png)

<p align="center">
  <a href="https://www.patreon.com/cw/Hoverbike"><img src="https://img.shields.io/badge/Support-Patreon-orange?logo=patreon&amp;style=for-the-badge" alt="Support on Patreon"></a>
  <a href="https://hoverbike.crd.co"><img src="https://img.shields.io/badge/Hoverbike-Website-teal?logo=carrd&amp;style=for-the-badge" alt="Hoverbike's website"></a>
  <a href="https://ayakamods.com/mods/dsms-mod-loader.3661/"><img src="https://img.shields.io/badge/Download-AyakaMods-blue?style=for-the-badge" alt="Download on AyakaMods"></a>
</p>

# DSMS Mod Loader for DragonSword: Awakening

Switch outfits, weapon appearances, and custom meshes **in game** without replacing the original game packages. Try a ready-made preset first, then build your own from a small JSON file. Your first JSON-only test does not require Unreal Editor.

**Preset pack: v0.9 · Game target: Windows / Steam 1.2.0 · Profiles: JSON v3**

[Install the loader](Documentation/02-ModLoader-Installation.md) · [Download presets v0.9](Presets/DSMS_Official_Presets_v0.9.zip) · [Make your first preset](Documentation/04-Creating-JSON-presets.md)

> [!IMPORTANT]
> Download the latest JSON preset pack [Here](Presets/DSMS_Official_Presets_v0.9.zip) (**v0.9**).
>
> **Older versions:** [v0.8.2](Presets/DSMS_Official_Presets_v0.8.2.zip) | [v0.8.1](Presets/DSMS_Official_Presets_v0.8.1.zip) | [v0.8.0](Presets/DSMS_Official_Presets_v0.8.0.zip) | [v0.7.2](Presets/DSMS_Official_Presets_v0.7.2.zip) | [v0.7.1](Presets/DSMS_Official_Presets_v0.7.1.zip) | [v0.7.0](Presets/DSMS_Official_Presets_v0.7.0.zip)
>
> The preset ZIP is **not the loader**. Get the runtime separately from [GitHub Releases](https://github.com/Hoverbike51/DSMS-ModLoader/releases) or [AyakaMods](https://ayakamods.com/mods/dsms-mod-loader.3661/). Check the version on the download page; the preset pack can ship ahead of a runtime mirror. Do not assume an older runtime or database PAK includes the latest DLC-specific behavior and icons.

![DSMS Mod Loader in game with the gold-and-parchment theme](Previews/DSMS-Patreon-Theme-Preview.png)

**The theme shown here is available exclusively on [Patreon](https://www.patreon.com/cw/Hoverbike).** The standard Mod Loader and preset pack are separate; Patreon is not required to use them.

## What's new in v0.9

- **CURRENT** shows profiles for the active character.
- Outfit and weapon presets restore independently across sessions when the character is ready.
- Toggle supported outlines and weapon visibility in the Details panel, alongside live morph sliders and icon previews.

## Try it in game

1. [Install the runtime and preset pack](Documentation/02-ModLoader-Installation.md). Start the game and load a save into a playable world.
2. Select a character already unlocked in your save. Press **F5**, choose **CURRENT** (v0.9) or **Costume**, then pick that character's **Main Outfit** to confirm the selector applies it.
3. Press **F5** to close the panel. Press **F6** after editing or adding a JSON. **Restart the game after replacing a PAK or Lua files.**

Use the loader in solo play and use only characters and DLC you already own or have unlocked. Leave target protection enabled.

## Choose a guide

| What you want to do | Start here |
| --- | --- |
| Understand what the loader can change | [Overview](Documentation/01-Overview.md) |
| Install, upgrade, or undo a test | [Loader installation](Documentation/02-ModLoader-Installation.md) · [Preset installation](Documentation/03-Installing-presets.md) |
| Author a working starter profile | [First JSON preset and field reference](Documentation/04-Creating-JSON-presets.md) |
| Build a retexture, multipart weapon, or outfit with accessories | [Advanced presets](Documentation/05-Creating-Advanced-JSON-presets.md) |
| Cook new meshes and materials in Unreal Engine 5.3 | [Unreal PAK workflow](Documentation/EXTRA/Unreal-Route-Full.md) |
| Diagnose a missing mod or animation failure | [Troubleshooting](Documentation/06-Troubleshooting.md) |
| Check release changes or installation paths | [Changelog](Documentation/00-Changelog.md) · [Path reference](REFERENCE.md) |

[HoverMods Vault](https://hoverbike.crd.co) · [Support on Patreon](https://www.patreon.com/cw/Hoverbike)
