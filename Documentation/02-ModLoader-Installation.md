# Install the loader on Windows

Test target for the v0.9 preset pack: **DragonSword: Awakening 1.2.0 (Steam)**. Close the game and back up your saves before testing mods. Keep any unrelated mods and custom presets outside the scope of an update.

## 1. Identify the game root

In Steam, open **Manage → Browse local files** for DragonSword: Awakening. The folder that opens should already contain **DS**. Install into that folder, not into `DS` itself or into an extra folder named after the ZIP.

## 2. Install the runtime

1. Follow the [UE4SS experimental release instructions](https://github.com/UE4SS-RE/RE-UE4SS/releases) for a compatible build. Install into `DS\Binaries\Win64\` beside the game executable. Use the complete UE4SS layout supplied for your build rather than mixing files from different builds.
2. Download the matching DSMS runtime archive from [GitHub Releases](https://github.com/Hoverbike51/DSMS-ModLoader/releases) or [AyakaMods](https://ayakamods.com/mods/dsms-mod-loader.3661/). The GitHub **Source code** ZIP and the preset ZIP are not runtime packages.
3. If upgrading, move your old `HMVDSMeshSelector` folder outside `ue4ss\Mods` before installing the replacement. Make sure only one selector script folder is active. Preserve the archive's paths when extracting into the game root.

Check these paths, relative to the game root:

```text
DS\Binaries\Win64\ue4ss\Mods\HMVDSMeshSelector\enabled.txt
DS\Binaries\Win64\ue4ss\Mods\HMVDSMeshSelector\Scripts\main.lua
DS\Content\Paks\LogicMods\HMV_DS_MeshSelector_UI.pak
DS\Content\Paks\~mods\DSMS_HMV_899_DATABASE.pak
```

The LogicMod PAK provides the menu and belongs in **LogicMods**. The matching database PAK supplies shared UI textures and belongs in **~mods**. Keep only one copy of the database PAK under ~mods, including its subfolders. Use the database provided with the runtime/update you are testing; an older database can show generic or missing icons even when a preset applies.

## 3. Add profiles and smoke-test

Install the [v0.9 preset pack](../Presets/DSMS_Official_Presets_v0.9.zip) as described in [Installing presets](03-Installing-presets.md). Start the game, load a playable world, select an unlocked character and press **F5**. Apply its **Main Outfit**. The default outfit may look unchanged: it is a control test for successful application, not a visual showcase. If needed, look for `Applied` and `Post-apply verification` in `DS\Binaries\Win64\ue4ss\UE4SS.log`.

The v0.9 runtime is the default-theme edition. The presets and documentation are on GitHub; check the runtime download page separately for the matching archive.

If F5 does nothing, check the script and LogicMod paths before editing any JSON. See [Troubleshooting](06-Troubleshooting.md).
