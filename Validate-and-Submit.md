# Validate and submit your change

![Level: Beginner](https://img.shields.io/badge/level-new-green)

Check your files with the same tools the repository runs, then open a pull
request. This is the final step of every task in this wiki.

## Prerequisites

- Python 3 installed.
- A fork of the community repository.
- Your edited files saved.

## Run the validators

Run these from the repository root. Each prints a count of what it checked and
exits successfully, or names the file and the problem and exits with an error.

| You edited | Run |
|---|---|
| anything, always | `python tools/content_hierarchy.py --validate-only` |
| `runway_configs.json` | `python tools/runway_configs_manifest.py --validate-only` |
| `procedure_options.json` | Follow the indexed-data sequence below |
| `constraints.json` | Follow the indexed-data sequence below |
| `mva.json` | `python tools/mva_manifest.py --validate-only` |
| `misc_drawings.json` | `python tools/misc_drawings_manifest.py --validate-only` |
| `sector_definitions.json`, `sector_configs.json`, `sector_influence.json` | `python tools/sector_data_manifest.py --validate-only` |
| `colors.json`, `style.json` | `python tools/color_profiles_manifest.py --validate-only` |

A passing run looks like this:

```text
Validated 129 runway config files.
```

Every one of these also runs automatically on your pull request. Running them
first is still faster than waiting for the result.

`procedure_options.json` and `constraints.json` are indexed by the exact bytes
committed to the repository. Prepare either one in this order:

1. Normalize the changed JSON with Prettier.
2. Regenerate its manifest with `--write`.
3. Check the source and generated manifest together with `--validate-only`.
4. Commit both the changed JSON and generated manifest.

For procedure options:

```text
npx prettier --write path/to/procedure_options.json
python tools/procedure_options_manifest.py --write
python tools/procedure_options_manifest.py --validate-only
```

For constraints:

```text
npx prettier --write path/to/constraints.json
python tools/constraints_manifest.py --write
python tools/constraints_manifest.py --validate-only
```

## Register a new terminal area or airport

A new `*_TMA` folder, or a new airport folder inside one, also needs one line in
`documentation/content_hierarchy.json`. The line records which FIR or ARTCC the
airport belongs to, so a maintainer can check that claim against published
source data:

```json
"K/KZAU/MKE_TMA": ["KMKE"]
```

Do not write it by hand. Create the folders first, then let the validator write
the line from what it finds on disk:

```text
python tools/content_hierarchy.py --register K/KZAU/MKE_TMA
```

If you skip this step, `Validate Content Hierarchy` fails on your pull request
and tells you the same command.

## What you do not need to do

- **Do not reformat unrelated JSON.** The repository normalises ordinary JSON
  formatting automatically after merge. The exception is a changed
  `procedure_options.json` or `constraints.json`: normalize that file before
  regenerating its manifest, using the exact sequence above.
- **Do not run** `tools/generate_us_runway_configs.py`. It is maintainer tooling
  that replays a one-off import, and it already disagrees with several shipped
  airports on purpose.

## Submit

1. Commit your change on a branch in your fork.
2. Open a pull request against `main`.
3. Title it `[FIR/Airport] Updated/Fixed/Added…` — for example
   `[ESSA] Updated MVAs`, or `[KZAU] Added KMKE`.
4. Say where the data comes from: chart, Chart Supplement, AIP, letter of
   agreement, facility SOP, or published noise procedure. A link is best.
   "Looks right on the map" is not enough to merge.
5. Wait for the required `validate` check to turn green, then for a maintainer
   review. Approval does not override a red required check; both are necessary.

## What the checks mean

Every pull request runs the required `validate` check, which executes the full
test suite and all release-input validators. Focused checks also run for the
matching changed files so failures have a clearly named home; skipped focused
checks do not block unrelated pull requests.

| Check | Inspects |
|---|---|
| Validate Community Repository (`validate`, required) | Full tests plus every validation that can stop the daily release. Runs on every pull request. |
| Validate Runway Configs | `runway_configs.json` |
| Validate Procedure Options | `procedure_options.json` |
| Validate Constraints | `constraints.json` |
| Validate MVA | `mva.json` |
| Validate Sector Data | The three `sector_*.json` files as one bundle |
| Validate Misc Drawings | `misc_drawings.json` |
| Validate Color Profiles | `colors.json` and `style.json` |
| Validate Player Routes | `ROUTES/player/` — written by the website, not by hand |

## Common mistakes

- Adding a terminal area or airport folder without its
  `content_hierarchy.json` entry.
- Changing or adding indexed JSON without committing its regenerated manifest.
- Reformatting unrelated files, which buries the real change in the diff.
- Opening the pull request from your fork's `main`, which makes later fixes
  harder to keep separate.
- Citing no source, which stalls the review however good the data is.

Next: back to [[Home]].
