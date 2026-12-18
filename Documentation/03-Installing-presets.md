# Install the official pack or an individual mod

## Official presets v0.8.2

1. [Install the runtime first](02-ModLoader-Installation.md) and close the game.
2. If upgrading, back up your old official preset folders outside `HMV_DS_SELECTOR` before replacing them. Do not delete custom author folders or keep a second copy of the same official JSONs anywhere under the scanned root.
3. Download [DSMS Official Presets v0.8.2](../Presets/DSMS_Official_Presets_v0.8.2.zip). Extract its **DS** folder into the game root (the folder already containing `DS`). Keep the subfolders intact. The archive's README and checksum manifest do not need to be copied into the game.
4. Launch the game, select an unlocked character, press **F5**, and choose the matching preset. **F6** rescans JSON files during play; it does not replace a full restart after a PAK update.

```text
DS\Content\Paks\~mods\HMV_DS_SELECTOR\
    _BASEGAME\
    _DLC\
```

The pack contains **96 active profiles** (57 costumes and 39 weapons) plus two archived Aria costume profiles with the suffix `.json.disabled`. Leave Rare 01 and Epic 01 disabled. An older copy ending in `.json` would still load: when upgrading, check that neither disabled costume has an active duplicate.

## Single custom mod

- Copy the author's `DSMS_*.pak`, if provided, to `DS\Content\Paks\~mods\`.
- Copy the loose `DSMS-*.json` beneath `DS\Content\Paks\~mods\HMV_DS_SELECTOR\`. For example: `HMV_DS_SELECTOR\YourName\MyOutfit\DSMS-YourName-MyOutfit.json`.
- Do not put loose profiles inside the PAK or next to the game executable. Subfolder names are for organization; the loader scans recursively. Each active `UniqueID` must be unique.
- Select the character named by `TargetCharacterID` before applying a preset. Back up or move a preset outside the scanned root to uninstall it; if it added a PAK, remove only that mod's PAK with the game closed.

[Make your first JSON](04-Creating-JSON-presets.md) · [Troubleshooting](06-Troubleshooting.md)
