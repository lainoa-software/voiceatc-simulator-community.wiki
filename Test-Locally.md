# Test locally before submitting

The repository is where you author a contribution. The game reads a separate test copy under `%APPDATA%\VoiceATCSimulator`.

Jump to [airport drop-ins](#airport-drop-ins), [visuals](#visual-approaches), [sectors](#repository-layout-datasets-and-sectors), [colours and styles](#colours-and-styles), [routes](#routes), or [cleanup](#restore-ordinary-downloads).

## Open the game data folder

Launch the game once, then close it. Press **Win+R**, paste the following and press Enter:

```text
%APPDATA%\VoiceATCSimulator
```

`<ICAO>` means your airport's uppercase code, without brackets. `<scope>` is the repository path to the FIR, terminal area, or colour profile.

## Airport drop-ins

Copy a single airport-scoped file to `community\<dataset>\local\<ICAO>.json` and restart the game:

| Source file | Game destination | Expected result |
|---|---|---|
| `runway_configs.json` | `community\runway_configs\local\<ICAO>.json` | Named flows appear in New Session's runway selector. |
| `procedure_use.json` | `community\procedure_options\local\<ICAO>.json` | Controls spawn availability, `join_from`, and aircraft filters. |
| `constraints.json` | `community\constraints\local\<ICAO>.json` | Applies chart altitude/speed restrictions on SIDs, STARs, and approaches. |
| `map_display.json` | `community\map_display\local\<ICAO>.json` | Sets MAPS layer defaults, curated waypoints, and `positions` overrides. |
| `mva.json` | `community\mva\local\<ICAO>.json` | Shows MRVA polygons and labels when the MVA layer is enabled. |
| `misc_drawings.json` | `community\misc_drawings\local\<ICAO>.json` | Shows drawings matching each active runway configuration. |

When using all three procedure files (`procedure_use.json`, `initial_climb.json`, `departure_variants.json`), place them at their repository-layout paths under `community\procedure_options\<scope>\<ICAO>\` with the global override active so each file keeps its Schema 3 filename.

### Your own agreed levels

To change one flow's agreed level locally, create `community\agreements\local\<ICAO>.json` (`{"agreements": [...]}`).

## Visual approaches

Place `visual_approaches.json` in:

```text
community\visual_procedures\overrides\<ICAO>.json
```

Or keep its repository path under `community\visual_procedures\<scope>\<ICAO>\visual_approaches.json` with the global override enabled. Restart the game to test the approach legs, sight references, and go-around procedure.

## Repository-layout datasets and sectors

For sectors, keep the Schema 3 terminal bundle files together beneath `community\sector_data\<scope>\`:

```text
community\sector_data\<scope>\sector_definitions.json
community\sector_data\<scope>\tma_definitions.json
community\sector_data\<scope>\tma_layout.json
community\sector_data\<scope>\tma_coordination.json
```

And place FIR/ARTCC files in the FIR folder above the terminal areas:

```text
community\sector_data\<FIR_SCOPE>\acc_definitions.json
community\sector_data\<FIR_SCOPE>\acc_layout.json
community\sector_data\<FIR_SCOPE>\acc_coordination.json
```

Enable `community\local_override.json` (`{"local_override": true}`) and restart. You can also place a terminal bundle under `customization\<NAME>_TMA\` to test local bundles directly.

## Colours and styles

Keep `colors.json` and `style.json` under `community\color_profiles\<scope>\` with `local_override.json` (`{"local_override": true}`).

## What the global override does

Create `community\local_override.json` with `{"local_override": true}` to pause online manifest downloads and discover local repository-layout files across `runway_configs`, `procedure_options`, `constraints`, `map_display`, `mva`, `misc_drawings`, `sector_data`, `visual_procedures`, and `color_profiles`.

## Routes

Follow [[Routes]] and the website's draft workflow rather than copying local `routes.tsv` files.

## Restore ordinary downloads

Remove temporary test files from `community\*\local\`, `community\visual_procedures\overrides\`, and `community\local_override.json`, then restart online.
