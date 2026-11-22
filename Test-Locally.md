# Test locally before submitting

The repository is where you author a contribution. The game reads a separate test copy.
For supported local files, you can check the result before registering an airport or opening a PR.

Jump to [airport drop-ins](#airport-drop-ins), [visuals](#visual-procedures-and-their-companion-files),
[sectors](#repository-layout-datasets-and-sectors), [colours and styles](#colours-and-styles),
[routes](#routes), or [cleanup](#restore-ordinary-downloads).

## Open the game data folder

Launch the game once, then close it. Press **Win+R**, paste the following and press Enter:

```text
%APPDATA%\VoiceATCSimulator
```

All paths below are relative to that folder. Create missing directories. Back up any
file you are replacing outside this folder. Keep your editable original in your clone.

`<ICAO>` means your airport's uppercase code, without the angle brackets. `<scope>` is
the repository path to the terminal area or colour profile, not the airport directory.

## Airport drop-ins

Copy the source file, rename the copy to `<ICAO>.json`, and put it at the exact destination.
These drop-ins are read with either value of the global local-override flag.
**Restart the game after each edit** so cached data is reloaded.

| Source file | Game destination | Companions and expected result |
|---|---|---|
| `runway_configs.json` | `community\runway_configs\local\<ICAO>.json` | Airport/runways must exist in navdata. Named flows appear in the runway configuration selector. |
| `procedure_options.json` | `community\procedure_options\local\<ICAO>.json` | Referenced procedures must exist; install changed runway configs too. The airport shows Community procedures; check the selected procedures and initial climb. |
| `constraints.json` | `community\constraints\local\<ICAO>.json` | The named STAR and fix must exist. Inspect the corrected restriction in its route/vertical profile. |
| `map_display.json` | `community\map_display\local\<ICAO>.json` | Closed-beta builds only. The MAPS menu's FIX row shows CUR / ALL; check the listed points on CUR and the layers that start on or off. |
| `mva.json` | `community\mva\local\<ICAO>.json` | File metadata must cover that airport. Enable the MVA layer and inspect areas and altitude labels. |
| `misc_drawings.json` | `community\misc_drawings\local\<ICAO>.json` | File metadata must cover that airport. Check drawings in each referenced runway flow. |

If a terminal file serves several airports, test each one. For the drop-in method, copy
the same file under each airport's code; the source remains one shared terminal file.

### Your own agreed levels

To change one flow's agreed level without editing the terminal file, create
`community\agreements\local\<ICAO>.json` for the airport:

```json
{"agreements": [
  {"name": "EHAM_ARR_ARTIP", "descent": "F080"}
]}
```

A row with the `name` of a row in the shipped `tma_coordination.json` changes only the keys it gives.
A row with a new `name` adds a complete row (every key in [[TMA Coordination#agreements]]).
Start a new session after each edit. In New Session's flows view the changed gate shows the new
level as a Real tag, and the arrival's first call says the new level.

A row that breaks a rule (a unit the file lacks, a level like `F9`, a key no row takes, a name two of your rows
use) is skipped alone and the shipped level stays. The game log names it with a line starting `[agreements]`.
When your levels are right, put the same rows in the terminal file's `tma_coordination.json` and open a pull request.

### Example: VTBS runway configurations

The correct destination is:

```text
%APPDATA%\VoiceATCSimulator\community\runway_configs\local\VTBS.json
```

The file must identify `"airport": "VTBS"` and contain its runway configurations.
`community\local\VTBS\VTBS.json` is not a runway-config search location.

Check for your configuration names in New Session. **Community procedures** reports
procedure-options data; its absence does not mean your runway configurations failed to load.

## Visual procedures and their companion files

These use **`overrides`**, not `local`. The global override flag is not required.
Restart after editing; use a game build that supports the authored visual features.

| Source file | Game destination | Check |
|---|---|---|
| `visual_procedures.json` | `community\visual_procedures\overrides\<ICAO>.json` | Named approach and runway variant are available. |
| `visual_sight_references.json` | `community\visual_sight_references\overrides\<ICAO>.json` | Matching sight objects make the intended variants available on current clients. |
| `visual_go_arounds.json` | `community\visual_go_arounds\overrides\<ICAO>.json` | The charted go-around uses the matching approach/variant IDs. |

Install the approach and its sourced sight-reference file together. Include a go-around
only where the chart publishes one. An approach label alone cannot supply missing sight
geometry. Follow [[Visual Procedures]] for evidence and behavior checks.

## Repository-layout datasets and sectors

For sectors, keep the terminal files together beneath:

```text
community\sector_data\<scope>\sector_definitions.json
community\sector_data\<scope>\tma_structure.json
community\sector_data\<scope>\tma_coordination.json
```

A FIR's centre units, and its optional centre-to-centre letters, go in the FIR folder above
the terminal areas. A bundle reads the nearest folder above it that holds `acc_structure.json`,
so one copy serves every terminal area of the FIR:

```text
community\sector_data\L\LE\LECB\acc_structure.json
community\sector_data\L\LE\LECB\acc_coordination.json
```

For example, Stockholm's `<scope>` is `E\ES\ESAA\ESOS_Y\ESOS_APP`.
Install any changed airport runway configurations separately using the drop-in table.
Enable the global override below to protect the sector files from startup sync, then restart.
Select the airport and runway flow; check the available layouts, their positions and frequencies,
the displayed boundaries and the active airports each layout serves.

To try a [[TMA Structure]] bundle, copy the whole terminal folder, with its `tma_structure.json`
and `tma_coordination.json`, to `%APPDATA%\VoiceATCSimulator\customization\<NAME>_TMA\`, then restart.
New Session lists the file's positions, or shows **TMA ERROR** and the first problem.

Runway configurations, MVA, drawings, procedure options, constraints and map display can also use
repository-layout copies with the global override active. Keep the original filename under
`community\<dataset>\<repository-path>`, for example:

```text
community\runway_configs\L\LE\LECB\LECB_E\PALMA_TMA\LEPA\runway_configs.json
```

Use one method for an airport while testing. A drop-in takes priority over a hierarchy
copy; multiple copies can hide the file you are editing. Prefer drop-ins for a first test.

## Colours and styles

Keep these files in a profile scope under `community\color_profiles\<scope>\`:

| File | Requirement | Expected result |
|---|---|---|
| `colors.json` | Required base profile | Radar colours change at that scope. |
| `style.json` | Optional, beside `colors.json` | Target symbols, trails and label connections change. |
| `local_override.json` | Set `{"local_override": true}` in this scope | Protects the scope and enables local profile discovery. |

For example, a copy of the Spanish regional profile goes under
`community\color_profiles\L\LE\`. A more specific profile or a saved personal choice can
take precedence; test the intended airport.

Restart to discover the profile and after each colour or style edit.

## What the global override does

The switch is `community\local_override.json`:

```json
{"local_override": true}
```

It pauses startup/retry downloads for participating datasets, including runway configurations,
MVA, drawings, sectors, colour profiles, procedure options, constraints and map display, and enables
their supported local discovery. New Session shows **Community updates paused**.
It is not a universal switch: routes remain managed and visual overrides use their own paths.
A scope-local colour-profile override is preferable when only that profile needs protection.

## Routes

There is no supported route-table drop-in in this workflow. A legacy
`community\routes\local\routes.tsv` is ignored, even with the override active.
Use the website's draft validation described in [[Routes]]. In-game checking of the
published route follows acceptance/publication and a game restart; do not publish a
practice route merely to test the editor.

## Restore ordinary downloads

1. Close the game and save your authored files outside the game directory.
2. Move only your test drop-ins and visual overrides out of their searched folders.
3. Restore backed-up files you replaced in sector/profile/repository-layout folders;
   remove only files you introduced for this test.
4. Restore any previous override flags, or set the flags you enabled to `false`.
5. Restart online, allow sync to finish, and check the ordinary configuration/profile.

Turning the global flag off does **not** disable airport drop-ins or visual overrides.
Do not delete the whole community directory or edit cached manifests to troubleshoot.
If the expected downloaded result is still absent, follow [[Troubleshooting]].
