# Infinity

A party AI script for Infinity Engine games (Baldur's Gate, Icewind Dale, Planescape: Torment and similar).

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
