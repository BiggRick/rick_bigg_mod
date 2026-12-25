---
name: near-infinity-inspect
description: Inspect Baldur's Gate game resources (SPL, EFF, ITM, CRE, and others) by exporting them to XML with the Near Infinity command line tool, and read named fields from the result. Use when asked to check a spell, effect, item or creature, to verify a mod file after building it, or to find which resource holds a given value.
---

# Near Infinity: inspect resources

Export a resource to XML with Near Infinity's `PrintGameObjectsToXml` tool and
read the fields from the output. Use this for read-only checks. To write or
change a resource, use the `near-infinity-author` skill.

## 1. Locate Near Infinity (never assume a path)

Near Infinity is not always in the same folder. Resolve it in this order and
stop at the first hit:

1. The environment variable `NEAR_INFINITY_HOME`, if set. It must point at the
   folder that holds `NearInfinity.jar`.
2. The file `.github/near-infinity-location.txt` in the repository, if it
   exists. Its first non-empty line is the folder path.
3. Otherwise search these known locations for `NearInfinity.jar`:
   - `C:\Games\Mods\IE\near-infinity-source\NearInfinity`
4. If none is found, ask the user where Near Infinity is installed, and then
   offer to save the answer to `.github/near-infinity-location.txt`.

Check that the folder contains `NearInfinity.jar` and `command_line_tools`
before using it. Never hardcode the folder in a command.

## 2. Locate the game

The game folder is `C:\Games\Steam\steamapps\common\Rick_Mod_work`. It contains
`chitin.key`, `weidu.exe` and `override\`. Keep it as a variable, the same way
as the Near Infinity folder. Use the game's `chitin.key` as the `game` value.

## 3. Export to XML

Write a JSON config to the scratchpad directory (do not put it in the repo).
Use forward slashes in the JSON:

```json
{
  "game": "C:/Games/Steam/steamapps/common/Rick_Mod_work/chitin.key",
  "weidu": "C:/Games/Steam/steamapps/common/Rick_Mod_work/weidu.exe",
  "resourceRegexp": ["^BARDSONG\\.SPL$"],
  "output": "<scratchpad>/xml",
  "existingFolder": "create_overwrite"
}
```

To export a file from the repository instead of the game, use `looseFiles`
with the full path and set `resourceRegexp` to `["^nomatch$"]`:

```json
{
  "game": "C:/Games/Steam/steamapps/common/Rick_Mod_work/chitin.key",
  "weidu": "C:/Games/Steam/steamapps/common/Rick_Mod_work/weidu.exe",
  "resourceRegexp": ["^nomatch$"],
  "looseFiles": ["C:/Games/Steam/steamapps/common/Rick_Mod_work/rick_bigg_mod/copy/TB#CL017.SPL"],
  "output": "<scratchpad>/xml",
  "existingFolder": "create_overwrite"
}
```

Run from the Near Infinity folder:

```
java -jar NearInfinity.jar --run-tool PrintGameObjectsToXml <config.json>
```

Count the failures with `grep -c failed` on the output. Zero means the
export succeeded. A `NullPointerException` in `ResourceFactory.getResource`
means the input file is malformed, not that Near Infinity is broken. Check
the header counts and offsets of the file before reporting a Near Infinity
bug.

## 4. Read the fields

Each field in the XML has an `offset`, a `size`, and a `value` plus a readable
label. Useful checks:

- SPL: spell type (offset 0x1C), ability count (0x68), effects offset (0x6A),
  then each ability's `Type`, `Min level`, `Projectile`, and its effects.
- EFF: `Type`, `Target`, `Timing`, `Duration`, and `Resource` (0x70 in EFF V2).
- ITM and CRE: use the field labels directly.

Report values by name, not by offset, unless the user asks for offsets.

## 5. Limits

- The tool does not export 2DA files ("Resource has no structured fields").
  Read 2DA files as text instead.
- Only the resource types Near Infinity supports can be exported.
