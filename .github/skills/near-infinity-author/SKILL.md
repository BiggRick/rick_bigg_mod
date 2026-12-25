---
name: near-infinity-author
description: Create or change Baldur's Gate game resources (SPL, EFF, ITM) for this mod through Near Infinity. Use when asked to write a new spell, effect or item, to alter a field of an existing resource, or to rebuild a binary built by hand. Covers the XML-to-binary converter once it exists, and the checks to run after every change.
---

# Near Infinity: author resources

Create or change game resources through Near Infinity. Do not compute binary
offsets by hand.

Read `near-infinity-inspect` first for locating Near Infinity and the game,
and for exporting resources to XML.

## Workflow

1. Export a similar existing resource to XML with `near-infinity-inspect`, to
   use as a template. Use a vanilla file, or the matching `TB#CL0xx` file.
2. Copy the XML to the scratchpad folder and edit the named fields only:
   ability types, minimum levels, effect opcodes, `Target`, `Timing`,
   `Duration`, `Probability`, and `Resource`. Keep spell names and description
   references unchanged unless the task asks for a change.
3. Convert the XML back to a binary file with the converter. Write the output
   to the repository path (`copy\` for effect-only files, `spell\` for files
   with in-game strings).
4. Re-export the binary to XML and compare it with the edited XML. Every
   changed field must match.
5. Run the checks below.

## Checks after every change

- Export the new file with `near-infinity-inspect`. Zero failures is required.
- Check that each `Min level` is set, and that every ability's effect range
  lies inside the effects list.
- Check that the file is in the right folder for its use: `copy\` for
  effect-only files, `spell\` for files with in-game strings.
- Do not run `check-tpa-quotes.ps1` until the `.tp*` edits are saved. Run
  `check-duplicates.ps1` if a `COPY` or `SAY` line changed.

## Rules for this mod

- Only one spell ability applies per cast: the one with the highest minimum
  level the caster meets. A level-12 ability must therefore carry every
  effect that should apply at level 12, not only the new ones.
- `AP_` spells cannot scale by level internally. Reapply them at level 12 with
  a second ability (or a second `CLAB` entry).
- Use timing 0 (seconds) or 9 (permanent). Never use ticks.
- Projectiles: use the value of `INAREAPA` from the repository's
  `2da\projectl.ids` (0x9D), not from the game override. `change_msec_pro`
  handles the mapping.
- Damage-type bonuses cannot be combined in one effect. Use one opcode 332
  effect per element.
- Creature-gender targeting (for example summoned creatures, genders 6 and 9)
  is done with a second spell that applies opcode 326 once per gender.
