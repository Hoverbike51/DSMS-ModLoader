# Troubleshooting

Start with a shipped **Main Outfit** on a character already unlocked in your save. Confirm it applies before adding a custom PAK. Check `DS\Binaries\Win64\ue4ss\UE4SS.log` after every test and change one variable at a time.

| Symptom | First check |
| --- | --- |
| F5 does nothing | Load into a playable world. Verify the UE4SS startup log, the selector's `enabled.txt` and `Scripts/main.lua`, and the UI PAK under `LogicMods`. |
| Preset not listed | Put `DSMS-*.json` under `~mods/HMV_DS_SELECTOR`. Check for duplicate `UniqueID`, invalid JSON, a `.json.disabled` suffix, and an incompatible filter. Press **F6**. Search for `JSON scan` or `JSON warning`. |
| Preset rejected | Select the character named by `TargetCharacterID`. Do not disable target protection to force a mismatch. |
| Asset could not be loaded | Check the `DSMS_*.pak` prefix, correct `~mods` folder, compatible cook and exact Unreal object path. Restart after replacing a PAK. Remove duplicate older versions from the game's mod folders. |
| Only the icon is missing | Check the installed database PAK, the exact texture and `CharacterIconPath` or `WeaponIconPath`. Test whether the actual outfit or weapon still applies. |
| CURRENT lists the wrong character | F5 to close and reopen on the active character, or press F6 with the v0.9 runtime. |
| A preset does not restore after restart | Confirm the preset was successfully applied, its UniqueID still exists, and the registry folder is writable. Open the selector in a playable world and apply it once. |
| A contour stays visible | Check Outline in Details. The toggle controls supported outline layers, not a contour painted into a texture or baked into a material. |
| Nothing looks different on Main Outfit | It restores the default appearance; look for `Applied` and post-apply checks in the log. |

## Animation and physics

- **Body stuck in A/T-pose:** first return to the known-good base preset or restart. Confirm the custom mesh uses the exact target skeleton, bind pose and compatible bones. Test the native gameplay animation by itself. Disable your custom linked physics and embedded post process separately on a test copy to isolate failures. A running AnimBP or tick flag is not proof that the body is receiving a pose.
- **Body animates, clothing is rigid:** the Physics Asset supplies collision bodies and constraints; it does not replace a compatible secondary-animation graph. Verify the garment bones, linked physics layer and its input pose. Do not replace the full gameplay AnimBP to force physics.
- **Animation works until switching presets:** repeat Base → Mod → Base and reload a map. Check that overlays, secondary components and overrides from the previous profile are cleared.

## Materials, UVs and morphs

- Grey or missing material: check the cooked material and its textures, exact slot index (zero-based), and intended override reset.
- Patterns smeared across an otherwise correct silhouette: verify the texture atlas matches the mesh UVs. A valid material path or a correct slot does not prove a matching atlas. Don't flip the texture as a first guess.
- Invisible morph control: verify the target exists on the selected mesh and that the name is exact. `Locked: true` applies the value but hides the control; slider limits come from `Min` and `Max` when supplied. Session edits do not rewrite JSON.
- If the game crashes during startup, close it and move the newest custom PAK out of the game folder, then retest with the known-good setup. Check UE version, standalone legacy PAK output, and packaged dependencies before reinstalling.

When reporting a problem, include the game build, runtime version, preset ID, switching sequence and relevant log lines. Redact personal paths and never post saves or keys. [Open an issue](https://github.com/Hoverbike51/DSMS-ModLoader/issues)
