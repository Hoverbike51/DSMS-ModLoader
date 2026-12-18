# v0.8.2 path and shortcut reference

All disk paths below are relative to the **game root**, the Steam folder containing `DS`.

| Purpose | Path or value |
| --- | --- |
| UE4SS executable folder | `DS\Binaries\Win64\` |
| Runtime Lua | `DS\Binaries\Win64\ue4ss\Mods\HMVDSMeshSelector\Scripts\main.lua` |
| Runtime log | `DS\Binaries\Win64\ue4ss\UE4SS.log` |
| UI LogicMod | `DS\Content\Paks\LogicMods\HMV_DS_MeshSelector_UI.pak` |
| Shared icon database | `DS\Content\Paks\~mods\DSMS_HMV_899_DATABASE.pak` |
| Custom asset PAK | `DS\Content\Paks\~mods\DSMS_YourMod.pak` |
| Loose JSON v3 profile | `DS\Content\Paks\~mods\HMV_DS_SELECTOR\YourName\DSMS-YourPreset.json` |
| Temporarily disabled profile | `DSMS-YourPreset.json.disabled` |
| Open/close menu after a map loads | **F5** |
| Rescan JSON | **F6** |

Unreal object paths are **not Windows paths**: `/Game/MODS/YourName/MyMod/Mesh/SK_MyMesh.SK_MyMesh` maps to a package below the project's `Content/MODS/YourName/MyMod/`. Preserve case, and use the exact object name. Generated Blueprint class paths normally end with `_C`.

[Install the loader](Documentation/02-ModLoader-Installation.md) · [Unreal project and PAK setup](Documentation/EXTRA/Unreal-Route-Full.md)
