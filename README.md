# Infinity party AI

Infinity.BS is a party behavior script for games based on the Infinity Engine. It tracks when party members detect enemies and uses that information to decide how they should act.

Back up your saves and any existing script before trying it. Game editions, expansions and other mods can change which actions work. Check the [installation notes](#install) for the expected script location.

## Contents

| File | Description |
| --- | --- |
| `Infinity.BS` | The script, in the engine's compiled-script text format (blocks of `SC`, `CR`, `CO`, `TR`, `AC`, `RE`). It is 169 KB. |

The script uses the global variables `GLOBALu_Player1DetectEnemy` to `GLOBALu_Player6DetectEnemy` and `GLOBALu_AnyoneDetectEnemy` to track whether each party member, or anyone in the party, has spotted an enemy, and acts on that state.

## Install

1. Copy `Infinity.BS` into the game's `override` folder.
2. Assign the script to your party members. Use a script-assignment tool such as **Near Infinity** or **Shadow Keeper**, or the in-game script selection if your game version has one.
3. Start or load a game. Scripts are read when an area loads.

## Notes

- Back up your saves before assigning the script.
- The script format and `.BS` extension are specific to Infinity Engine tooling. To read or edit it as source, decompile or open it in Near Infinity.
- Behavior may differ between games and mods because trigger and action IDs vary slightly between engine versions. Test in a fresh area before relying on it.
- `Releases/0.0.1/Infinity.BS` is the released copy.

## Author

Gorstak

## Legal disclaimer

Game versions and mods can change how the scripts behave. Back up saves and configuration before installing. The games and their assets belong to their respective rights holders.

This project is provided as is. To the extent permitted by law, the authors and contributors disclaim warranties and liability for harm arising from its use. This notice does not change any applicable license or limit rights that the law protects.
