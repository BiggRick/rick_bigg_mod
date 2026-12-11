# Stratagems spell selection and Spell Revisions levels

This note records the relevant Spell Revisions and Sword Coast Stratagems findings, the design of Rick & Bigg Mod component 300, and follow-up debugging discoveries. Update it as this investigation continues.

## Spell Revisions: WIZARD_CHAOS

In `spell_rev/components/main_component.tpa`, Spell Revisions changes the level-5 spell IDS entry `2508 WIZARD_CHAOS` to `2508 WIZARD_WAVES_OF_FATIGUE`. It then copies `spell_rev/spwi7##/spwi711.spl` into the game and appends `2711 WIZARD_CHAOS` to `spell.ids`. The copied SPL's level field at offset `0x34` is 7.

There is no `ADD_SPELL` directive for this Chaos spell: Spell Revisions installs it with `COPY` and registers its name with `APPEND spell.ids`. Thus the old level-5 IDS name becomes Waves of Fatigue, while the new Chaos spell is level 7. Scroll resources are outside the scope of this investigation.

## Stratagems caster allocation

The principal entry points are `enforce_mage` in `stratagems/mage/mage_shared.tph` and `enforce_priest` in `stratagems/priest/priest_shared.tph`. Each loads spell data and individual overrides, initializes caster properties, determines a caster type and kit-specific spell lists, gets the caster level, and allocates spells. The mage entry point also builds and installs an AI script. The priest path handles divine casters, including druids.

`find_mage_type` selects a kit and choice list from class, kit data, race, and special creature cases. For example, the Diviner mapping selects the `diviner` list and uses the Conjurer defensive list. Spell choices are level-indexed tables under `mage/spellchoices/<base>/<kit>.2da`. For each remaining spell slot, the allocator uses the kit-and-level list and `substitute_spells` randomly chooses from its candidates. Repeated candidates therefore increase their selection weight. Kit, race, alignment, game, and mod-specific swaps can then change the result; defensive choices are handled separately.

`always.tph` selects the base choice folder. IWDEE uses `iwd`; otherwise Spell Revisions is detected from `dvimhere.mrk` and normally selects `demivrgvs`. IWDification arcane component 30 (or Stratagems' `dw_iwdspells_arcane_installed` label) enables the IWD arcane set; its divine component 40 and `dw_iwdspells_divine_installed` label do the same for divine spells. When Spell Revisions and IWD arcane spells coexist, the `iwd_overrides_sr` setting can make IWD choices take precedence. To add another mod/component, extend this detection and select a matching table set. To support a kit, map it to a choice-list name and add its choice and, if needed, defensive table.

The common `initialise_enforce_caster` flags include `accept_level`, `assign_hla`, `game_is_bg1`, `spells_are_bg1`, `spells_are_not_bg1`, `prebuff=N`, `no_script`, `druid_mage`, `detect_invisible`, and `skip_defensive_spells`. `allocate_mage_spells` takes integer inputs `level`, `spells_are_bg1`, `refinements`, and `skip_defensive_spells`, and string inputs `class`, `kit`, `race`, `filename`, `spell_list`, and `spell_list_defensive`. The priest allocator additionally takes `fighter`, `wisdom`, and `god`. The local `rbm_enforce_mage` and `rbm_enforce_priest` functions also accept optional `spell_selection` and `spell_selection_defensive` strings. When omitted or empty, they use the selections inferred by the existing caster/kit logic. The high-level functions continue to take `arguments` and optional `script`.

### Explicit spell-choice selectors

Use `spell_selection` to choose the local base-choice table (`mage_spellchoices/<name>.2da` or `priest_spellchoices/<name>.2da`) and `spell_selection_defensive` to choose the matching defensive function/file (`mage_spellchoices_defensive/<name>.tph` or `priest_spellchoices_defensive/<name>.tph`). These override only the two choice sources; `kit`, `class`, `race`, `filename`, deity, script, and other per-creature settings continue to be inferred or read from the corresponding `mage/override/*.2da` or `priest/override/*.2da` inputs.

For example, to give a mage the Diviner base table and Conjurer defensive choices regardless of the kit inferred from the CRE:

```weidu
LPF rbm_enforce_mage
  STR_VAR filename="%SOURCE_RES%" arguments=~accept_level~
          spell_selection=diviner spell_selection_defensive=conjurer
END
```

Priests use the same parameters, e.g. `spell_selection=cleric_good spell_selection_defensive=cleric`. Leave either selector empty to retain its inferred default independently of the other selector.

## Rick & Bigg Mod component 300

Component 300 patches `SPWI711.SPL` to level 6, copies the installed `TRANZI.CRE` to `RBMTRNZG.CRE`, and makes the copy a level-12 Diviner. It runs Stratagems' mage setup (`file=mage`, `location=mage`, `version=1`) before calling the local `rbm_enforce_mage`, so SCS loads its mage data, resources, and sequencer choices and then performs normal defensive selection and script generation. The generated BCS is assigned to the CRE's low script slot. Assertions cover the serialized CRE spell levels, Shield, level-6 Chaos, and the script file and assignment.

The test patches the SPL before SCS setup, then overrides `WIZARD_CHAOS_LEVEL=6` after setup and before allocation. SCS derives its cached spell-level variables from the numeric `spell.ids` entry; changing only the SPL header leaves that cached value at level 7. The test deliberately preserves the `2711 WIZARD_CHAOS` IDS mapping so its resource remains `SPWI711`, and changes only the test's SCS level variable plus the SPL's internal level. Its Lua entry maps `SPWI711` to level-6 Divination for Rick & Bigg's specialist memorization rule. The SPL's school is not changed.

SCS's sequencer builder does not create data for a `diviner` kit. The local allocator therefore keeps `kit=diviner` for spell-table selection but maps only the sequencer lookup keys to `conjurer`, which is also the defensive list used for Diviners. The local script-base resolver gives Diviners the generic mage script instead of labeling them as another specialist. SCS mage setup runs before loading this helper so its spell and sequencer data are initialized. Rick & Bigg helper functions use an `rbm_` namespace and do not replace SCS's global functions.

### Fine-tuning selected spells

The latest component-300 install log says it loaded `rick_bigg_mod/2da/borrowed_from_stratagems/mage_spellchoices/vanilla/diviner.2da` and `stratagems/mage/spellchoices_defensive/vanilla/conjurer.tph`. The active Diviner table's level-2 row contains `GLITTERDUST` twice. It is therefore a normal weighted candidate in this run, even though the Spell-Revisions-specific `demivrgvs/diviner.2da` has no Glitterdust. Repeated entries increase the chance of selection; they are not a guarantee. This test leaves Glitterdust unchanged.

To tune selection, edit the Diviner table for the base folder actually loaded by SCS. Rows are spell levels; each column is a candidate for filling a slot, and repeating a candidate increases its weight. The allocator first adds creature-specific `individual_choices` and applies preparatory race/creature substitutions, then fills remaining slots from the kit-and-level table, and finally applies specific, alignment, level, IWD/ToF/BG1, and Spell-Revisions swaps. Creature-specific preferences belong in the mage `spellchoice.2da` override; general kit preferences belong in the kit's spell-choice table; post-selection replacements belong in `mage/spell_swaps.tph`. Defensive spells are selected separately from `mage/spellchoices_defensive/<base>/<list>.tph`, so changing `diviner.2da` does not tune Shield or other defensive choices.

The mage and priest allocator functions are adapted locally, and their spell-choice assets are kept in Rick & Bigg Mod. Generic SFO helpers remain a Stratagems dependency. Component 300 requires Rick & Bigg Mod component 100 and Stratagems components 5900 and 6030. `AUTO_EVAL_STRINGS` is enabled in the TP2 because SFO initialization requires it.

Stratagems' `include` function in `sfo/general/lib_tools.tpa` preprocesses included source (including its `PUSH` and patch macros). Load the borrowed `.tph` through this SFO function rather than a plain WeiDU `INCLUDE`.

## Include-path debugging

`get_directory` treats `locabs` as the exact base path. By contrast, `location` is appended beneath `MOD_FOLDER` when `locbase` is empty. Since this component sets `MOD_FOLDER` to `stratagems`, passing the Rick & Bigg path as `location` caused the attempted path `stratagems/rick_bigg_mod/lib/borrowed_from_stratagems/mage_shared.tph`. A relative `locabs` value did not load the local helper definitions in the install run. The working path temporarily restores Rick & Bigg's `MOD_FOLDER` and passes `lib/borrowed_from_stratagems` as `locbase`; the borrowed file then switches back to Stratagems for nested includes. This is a path-resolution issue, not evidence that the SFO library itself must be copied.

## Validation status

- The reported path `stratagems/rick_bigg_mod/lib/borrowed_from_stratagems/mage_shared.tph` followed from passing the Rick & Bigg path as `location` while `MOD_FOLDER` was `stratagems`; resolving the local file through its own `MOD_FOLDER` and `locbase` fixed it.
- After changing the call to `locabs`, the targeted TPA quote check and the TP2 `--traify` parse passed.
- The duplicate scan completed and reported duplicate entries in existing item and spell files, unrelated to this component.
- After correcting the `location`/`locabs` mismatch, the install advanced past that include but then failed on `stratagems//mage_shared.tph`. The SFO resolver uses `component_loc` for unqualified includes; Stratagems' `mage/mage.tpa` includes `mage_shared.tph` without an explicit `locbase`. The test now sets `component_loc` to `mage` after loading `always.tph`, so this include resolves beneath `stratagems/mage`. WeiDU rolled the failed attempt back; `RBMTRNZG.CRE` and the Lua eligibility append were not left installed, and `SPWI711.SPL` remained level 7.
- The next attempt reached allocation and failed on `SEQ_DATA_MINOR_SEQUENCER_CONJURER_BASELINE_D.spl`. In the copied allocator, `skip_defensive_spells` seeds special sequencer tokens; the allocator later resolves `MS_DEFENSIVE` through `$seq_data`, normally populated by SCS's `build_sequencer` during its mage installation. The test only needs the selected wizard spells, so its local allocator now has a `selection_only` mode that omits those special slots instead of copying unrelated sequencer resources/configuration.
- With `selection_only` added, the next attempt requested `SEQ_DATA_MINOR_SEQUENCER_ENCHANTER_BASELINE_O.spl`, rather than the expected Diviner defensive slot. The debug log showed only SCS's `stratagems/mage/mage_shared.tph` being preprocessed; the local include's `locabs` was relative, not a filesystem-absolute directory, so the local helper definitions were never loaded. The local include now temporarily resolves through Rick & Bigg's `MOD_FOLDER` using `locbase`, then restores Stratagems' folder for its nested includes. The local kit resolver and allocator are namespaced to avoid collisions with SCS's own versions.
- With the local helpers loaded, installation reached the selection assertion but did not find `WIZARD_CHAOS`. The copied allocator reads `$spell_choices_mage(kit, level)`, while the test hook initially populated `$spell_choices(mage, kit, level)`; the hook now writes the array the allocator actually reads.
- A diagnostic retry confirmed the table contained `CHAOS`, but its `PHP_EACH` key variable was named `level`, overwriting the allocator's caster-level argument with the final table row (`9`). The table loop now uses `rbm_spell_level`, preserving the requested level-12 allocation. The first apparent install success was force-reinstalled after correcting this.
- An earlier selection-only attempt installed the level-12 Diviner copy and patched the SPL, but it skipped defensive choices and did not generate a script. `selection_only=1` was removed; the final test now uses the full SCS mage-enforcement path.
- The first full-allocation attempt lacked the Diviner sequencer data (`SEQ_DATA_MINOR_SEQUENCER_DIVINER_BASELINE_O.spl`); this was resolved by using the supported Conjurer sequencer data for Diviner script slots. The next attempt exposed that the upstream script resolver did not recognize Diviner; loading the local helper after SCS setup and using the generic mage script base fixed BAF/BCS generation.
- The level check then caught a subtle mismatch: SCS classifies `WIZARD_CHAOS` from `spell.ids`, not the SPL header. The test now overrides SCS's cached `WIZARD_CHAOS_LEVEL` after setup, and asserts that the serialized CRE stores Chaos in the level-6 slot.
- Component 300 is currently installed (`weidu.log` records `#300`). The latest Diviner CRE contains memorized level-5 and level-6 spells, including `SPWI711` (`WIZARD_CHAOS`) at level index 5 and `SPWI114` (`WIZARD_SHIELD`). Random candidate selection can change counts between installs; the test requires both levels to be present rather than asserting fixed counts. The CRE uses `tb#mg1`; `tb#mg1.bcs` exists, `SPWI711.SPL` is level 6 at offset `0x34`, and `override/L_en_US.lua` maps `SPWI711` to level-6 Divination.
- The latest successful install log contains a nonfatal SFO warning, `No recorded level for spell WIZARD_INVISIBILITY_MIRROR_IMAGE`, after the mage BCS has compiled. It does not prevent component installation; its runtime significance has not been investigated.

## Rick & Bigg script names and caster examples

Rick & Bigg's `rbm_determine_caster_script_name` mirrors the SCS name-selection behavior but uses the `tb#` namespace. It checks whether each candidate BCS already exists, starts at suffix `1` for each call, and increments until it finds an unused name. The mage and bard paths share the `mg` sequence; clerics and druids share the `pr` sequence. A guard rejects names longer than the CRE script field's eight characters, so `tb#mg1000` fails explicitly rather than being silently truncated. Mage allocation uses the local `rbm_enforce_mage`. Priest allocation now uses `lib/borrowed_from_stratagems/priest_shared.tph`, a Rick & Bigg-owned copy of SCS's priest shared logic with local `rbm_enforce_priest` and `rbm_allocate_priest_spells` entry points. It reads local spell-choice inputs and defensive functions before allocating, then builds and assigns the script. Its supporting priest functions and script builder are copied alongside those entry points so the priest path is locally maintained.

To supply a fixed script resref, pass it in `script` to the caster enforcement function and explicitly insert that script into the CRE. A supplied script name is used to compile the BCS but is not automatically written to the CRE; use a unique resref of at most eight characters:

```weidu
COPY_EXISTING ~SOME_MAGE.CRE~ ~override~
  LPF rbm_enforce_mage
    STR_VAR filename="%SOURCE_RES%" arguments=~accept_level~ script=~tb#mgfix~
  END
  LPF CRE_insert_script_low STR_VAR arguments=~tb#mgfix~ END
BUT_ONLY

COPY_EXISTING ~SOME_PRIEST.CRE~ ~override~
  LPF rbm_enforce_priest
    STR_VAR arguments=~accept_level~ script=~tb#prfix~
  END
  LPF CRE_insert_script_low STR_VAR arguments=~tb#prfix~ END
BUT_ONLY
```

Component 300 copies `TRANZI.CRE`, `VICONI6.CRE`, `CERND10.CRE`, and `GARRICK.CRE` to `RBMTRNZG.CRE`, `RBMCLRC.CRE`, `RBMDRUD.CRE`, and `RBMBARD.CRE`. It configures Tranzig as a level-12 Diviner, then uses Stratagems to allocate mage spells; the other copies exercise Cleric, Druid, and Bard allocation. Assertions verify each output CRE's class, a nonempty memorized-spell table, a generated `tb#` script of at most eight characters, and the existence of its BCS file. Cleric and Druid assertions also require a non-defensive spell to remain in the returned allocation, guarding against accidentally replacing the allocator's spell list with only defensive selections. The Diviner case additionally verifies level-5 and level-6 memorization, level-6 `WIZARD_CHAOS`, and defensive `WIZARD_SHIELD`. The latest successful install produced class IDs 1/3/11/5 and scripts `tb#mg1`, `tb#pr1`, `tb#pr2`, and `tb#mg2` for the Mage, Cleric, Druid, and Bard respectively.

## Local spell-choice assets

The local allocator now reads flattened mage and priest choice data from Rick & Bigg Mod instead of Stratagems' variant folders. The mage root contains 14 base-choice 2DAs and 9 defensive TPH files; the priest root contains 5 base-choice 2DAs and 2 defensive TPH files. For this EET+Spell Revisions install, the base choices use `demivrgvs` data; defensive data uses `demivrgvs` where available and otherwise the vanilla file. At runtime, `spell_selection` and `spell_selection_defensive` select filenames directly from these flat roots. When omitted, the inferred kit/list name is used. The Diviner table remains local because Stratagems has no Diviner base table.

The installed game is EET on the BG2 engine. Stratagems reads both BG1 and BG2 individual-override sources for EET, but not IWD; the local `mage/override/` and `priest/override/` tables therefore merge the EET-relevant BG1 and BG2 rows. Each root contains the six flat 2DAs read by the local loader: `spellchoice`, `kit`, `level`, `alignment`, `boolean`, and `variable`. The mage merged tables contain 21 spellchoice, 59 kit, 93 level, 27 alignment, 15 boolean, and 13 variable rows. Priest tables contain 2 spellchoice, 146 kit, 20 level, 0 alignment, 3 boolean, and 4 variable rows. There were no conflicting keys between the BG1 and BG2 sources. The loader reads these merged files directly and does not scan game-variant subdirectories.

These are per-creature overrides: `spellchoice` supplies explicit spell resrefs, `kit` sets a spellcaster kit or deity, `level` sets the caster level, `alignment` overrides alignment, `boolean` supplies script behavior flags, and `variable` supplies script variables. Blank tables are kept as empty inputs for the reader. The detailed entries below document the BG2-derived rows; the merged local files also include EET's BG1-only rows.

The local defensive files live under `rick_bigg_mod/lib/borrowed_from_stratagems/{mage,priest}_spellchoices_defensive` and define `rbm_defensive_spells_*` functions. For priests, each local file also supplies the matching Stratagems function name as a thin adapter; the local priest allocator loads that adapter before applying the defensive choices. The local mage allocator calls its namespaced defensive functions directly. The latest forced component-300 installation succeeded with local mage, priest, override, and defensive choices. The separate `stratagems/leveller` recruited-NPC autolevelling tables and loader were intentionally left under Stratagems.

### Active mage overrides

`mage/override/spellchoice.2da` contains explicit memorized-spell lists: `ILLASERA=BLACK_BLADE_OF_DISASTER`; `HLKANG=WISH`; `GORLIC01` gets five `MAGIC_MISSILE`, three `MELF_ACID_ARROW`, four `FIREBALL`, then `ICE_STORM`, `CLOUDKILL`, two `DELAYED_BLAST_FIREBALL`, and `INCENDIARY_CLOUD`; `FIRLCH01` gets four `FIREBALL` and three `INCENDIARY_CLOUD` before two `METEOR_SWARM`; `DW#THR01` and `DW#THR02` get two `BREACH` and two `DISPEL_MAGIC`; `KRUIN` gets five `ALARM` and `IMPROVED_CHAOS_SHIELD`; `DW#KPYU1` and `DW#KPYI1` get `HASTE`; `SUSUNEER` gets `SUMMON_FIEND GATE`; `SUJON` gets `SUMMON_FIEND SUMMON_FIEND GATE`; `SENDRO02` gets `SUMMON_FIEND CACOFIEND`; `HLLAYEN` gets `SUMMON_FIEND GATE`; `DEMMAG` gets `CACOFIEND`; `TOLGER` and `TOLGER2` get `SUMMON_FIEND CACOFIEND`; and `MAGE10A` gets two `POLYMORPH_OTHER`.

`mage/override/kit.2da` assigns: `TOLGER/TOLGER2=CONJURER`, `TELWRAI=NECROMANCER`; `DW#LICH1/2=CONJURER`, `DW#LICH3=DW_ELEMENTALIST_EARTH`, `DW#LICH4/5=INVOKER`, `DW#LICH6=DW_ELEMENTALIST_FIRE`, and `DW#LICH7/8/9=NECROMANCER`; `FIRLCH01=DW_ELEMENTALIST_FIRE`; `PPIREN2=NECROMANCER`; `SUJON=CONJURER`; `FINIREN=INVOKER`; `DROFOD02=NECROMANCER`; `PPWANEV2=NECROMANCER`; `PPDRA2=CONJURER`; `PPAPH2=ENCHANTER`; `LAVOK01/LAVOK02=NECROMANCER`; `MAGE18Z=NECROMANCER`; `HLLICH/LICHEL01=INVOKER`; `HLSHADE=NECROMANCER`; `HLKANG=NECROMANCER`; `DW#MELIS=CONJURER`; `KRUIN=WILDMAGE`; `AMLICH01=NECROMANCER`; `SUSUNEER/HLLAYEN/SENDRO04/DEMMAG=CONJURER`; and `YAGA02=DW_ELEMENTALIST_FIRE`.

`mage/override/level.2da` sets: `KRUIN=15`, `HLDEMI=30`, `DEMILICH=35`; `GITH04=6`, `RETHUG02=6`, `IRETH05=4`, `ISHTHF02=6`, `MAGE6A/B/C=6`; `GITH05=8`, `MAGE8B=8`, `SEVPAT03=8`, `XAPPREN1/2=8`; `DW#LICH1-9=25`; `UDTRAP04=27`, `GORAPR=22`; `MAGE14A/B/C/M=14`; `HLLAYEN=25`, `JARLICH=28`; `MAGE18A/B/C/D/E/Y=18`; `PPCOWLED=20`; `GRVLCH01=30`, `CHEVIL09=30`, `GORCAMB2=25`, `HLLICH=30`, `HLSHADE=30`, `LICHEL01=30`; `MAGE20/MAGE20B/MAGE20C=25`; `SARGRD06=22`; `TOLGER/TOLGER2=21`; `HLSHANG=29`, `HLKANG=30`, `FINIREN=35`, `SUJON=30`, `TELWRAI=20`; `REMAGE01=7`, `HLSION=22`, `PPIRENI2=30`, `PPWANEV2=18`, `YAGA02=27`, `NEVAZIAH=14`, `GORLIC01=33`, `GROMG08=24`, `IOGREMAG=7`, `DRUSH=7`, `OGRMAG01=7`, `HELLSLAY=30`, `FIRLCH01=33`, `SENLICH=34`; `FIRRAK01/RAKRUH01/SURAKRUH/TRRAK02/TRRAK04/SURAKW1-4=13`; `RAKRAJ01/SURAKRAJ/TRRAK01=15`; `RAKMAH01/SUADSAAN/SURAKMAH=17`; `DEMMAG=14`; and `MEKRAT=16`.

`mage/override/alignment.2da` sets `TOLGER`, `TOLGER2`, `COWENF2`, `DW#LICH1`, `DW#LICH4`, and `DW#LICH7` to `LAWFUL_EVIL`; `DW#LICH2`, `DW#LICH5`, `DW#LICH8`, `DADROW16`, `DADROW2`, `OBSHAL03`, `OBSHAL05`, `SENDAI7`, `UDDOOR05`, `UDDROW19`, `UDDROW50`, `CEDERIL`, `CEDELICH`, and `DW#MELIS` to `CHAOTIC_EVIL`; `DW#LICH3`, `DW#LICH6`, `DW#LICH9`, `SUJON`, `LAVOK01`, and `LAVOK02` to `NEUTRAL_EVIL`.

`mage/override/boolean.2da` sets `DoNotPrebuff` for `PPIRENI2`, `CLONE1`, `HLDEMI`, and `FINABAZ`; `NoSequencers` for `BAZDRA01`; and both `NoContingency` and `DoNotPrebuff` for `BHEYE`. `mage/override/variable.2da` sets `IRETHF05=Indiscriminate=True&IsPartyAlly=True`, `KRUIN=IsKruin=True`, `PPAPH2/PPDRA2/PPNALJ2/PPWANEV2=Indiscriminate=True&NeverGoHostile=True&IsPartyAlly=True`, `PPJON2=Indiscriminate=True`, `SENDAI=IsSendai=True`, `FINABAZ=IsKensai=True&IsAbazigalFinal=True`, and `DW#KPYI1/DW#KPYU1=IsTorgalYuanti=True`.

### Active priest overrides

`priest/override/spellchoice.2da` assigns `DROFOD04=GATE`.

`priest/override/kit.2da` maps caster resrefs to deities/kits as follows: `SPPAIN=AVENGER`, `TDR10A=AVENGER`, `TDR10B=SHAPESHIFTER`; `ACOLYTE1=TALOS`, `ACOLYTE2=LATHANDER`, `ACOLYTE3=HELM`; `AMMAJIRA=ILMATER`, `AMTCLER01/AMTCLER0=LATHANDER`, `AR18PRIE=CYRIC`, `ARENTHIS=LATHANDER`, `ARNWAR10=MASK`, `ARVAL/BHARVAL=LATHANDER`, `BARL=TALONA`, `BDPRST01=TYMORA`, `BERKREF=CYRIC`; `BHELM/BHOISIG=HELM`; `C6CLER1=LATHANDER`, `C6CLER2=HELM`, `C6CLER3=TALOS`; `CHEVIL07=LOLTH`, `CHGOOD09=CORELLON`, `CLDAD=TALOS`, `CLLATP01=LATHANDER`, `CLTALP01=TALOS`; `DADROW4/10/11/12/17/20/23=LOLTH`, `DAGHAUN1/2=TALONA`, `DAQILUE=LOLTH`, `DAWNMAS=LATHANDER`, `DCLERIC=CYRIC`, `DEMPIT=XVIM`, `DROFOD04/DROW04/DROW05/DROW07=LOLTH`, `FIRBAN02=CYRIC`, `FSHORDE5=GRUUMSH`, `GORSTA03/04=HELM`, `GORWOM04=XVIM`, `GPPRI1=MALAR`, `HEARTG3=TYR`, `HEARTG5=HELM`, `HELMBYR/HELMPR=HELM`, `HGBER01=KOSSUTH`, `HLCLERIC=XVIM`, `HGSKL01=BHAAL`, `HLSTAL=XVIM`, `HOBSHA01=SHAR`, `JADE4=MASK`, `JAEL01/02=LOLTH`, `JAERT04=CYRIC`, `JAHEI4=MASK`, `JAREV4=TYMORA`, `KAYSMG04=MASK`, `KENDAK=TYR`, `KPSOLD09/10=HELM`, `KUOCLE20=UMBERLEE`, `LATLARA=LATHANDER`, `LEGDOR=MASK`, `LOUTM03=TYMORA`, `LTALOS=TALOS`, `MVPRIES=CYRIC`, `OBSHAL07=MALAR`, `OISIG=HELM`, `ORC03=GRUUMSH`, `PCAPT06=XVIM`, `PPUMB01=UMBERLEE`, `REBAND05=SHAR`, `RECLER01=CYRIC`, `RECLER02=TALOS`, `RENGAA=XVIM`, `RETHUG03=MASK`, `SAERK=MASK`, `SCSAIN=LATHANDER`, `SCTELWYN=HELM`, `SCYARRYL=TALOS`, `SENPRI01=BHAAL`, `SENDAI2=BHAAL`, `SHTHOFF01=MASK`, `SHUGAR01/SHUGOD01/SHUGOD02/SHUGPR01=HELM`, `SLAPRI=CYRIC`, `SUDEMIN/SUELF10=CORELLON`, `TALKNI01/02=TALOS`, `TALMISS=TALOS` (appears twice in the source table), `TALVILON=TALOS`, `TERMER03=TALOS`, `TREVIL01=MASK`, `UDARDUL/UDCHAL/UDDOOR06/UDDROW12/14/15/31/35/36/UDIMRAE/UDPHAE01/02/VICPRI01=LOLTH`, `UDELF05=CORELLON`, `VVPRIEST=TALOS`, `WILMAT=ILMATER`, `YAGA04=KOSSUTH`, and `YSSOLD16=TALOS`.

`priest/override/level.2da` sets `YAGA04=28`, `CHGOOD09=27`, `CUARDUL=25`, `GORCAMB3=25`, `GORPRI1=25`, `GORWOM04=27`, `HGBER01=26`, `HGSKL01=25`, `KUOCLE20=29`, `SENDAI2=25`, `UDARDUL=25`, `DRSHNL01=14`, `HGNYA01=27`, `SENDAI8=24`, `GORSTA03/04=22`, and `HLSTAL=24`.

`priest/override/variable.2da` sets `NoGodCry=True` for `DAGHAUN1`, `DAGHAUN2`, `GORWOM04`, and `KUOCLER20`. `priest/override/alignment.2da` and `priest/override/boolean.2da` are intentionally empty in this BG2 dataset.
