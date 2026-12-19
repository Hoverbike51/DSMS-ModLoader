# What DSMS does

DSMS applies a loose JSON profile to an **existing playable character**. A profile can reuse assets already in the game or point to cooked assets from an author-supplied PAK.

- **Costume**: switch an outfit, with optional materials, secondary meshes, and physics.
- **Custom**: apply a compatible custom appearance to an existing character. It does not create a new playable character slot.
- **Weapon**: change weapon meshes or materials independently. Weapons with several parts need a matching entry for each part.

**Base Game** and **DLC** are filters, not unlocks. A file being present in the game or listed as a preset does not mean the outfit is available through normal gameplay. Do not select content you do not own. Keep target protection enabled.

The selector discovers loose JSON files in subfolders of `DS\Content\Paks\~mods\HMV_DS_SELECTOR\`. **F5** opens or closes the menu in a loaded world; **F6** reloads JSON profiles. New or replaced PAKs and scripts should be tested after a full restart.

**CURRENT** (v0.9) lists compatible profiles for the active character. The last selected outfit and weapon presets restore separately when the character is ready, including after relaunch. Outline and Weapon toggles and live morph sliders apply to the current session; they do not rewrite JSON. Baked material effects may not respond to the Outline toggle.

Start with an existing mesh and a small change. A custom model only needs a new PAK if you add cooked assets such as a new mesh, material or texture. [Installation](02-ModLoader-Installation.md) · [First JSON preset](04-Creating-JSON-presets.md) · [Path reference](../REFERENCE.md)
