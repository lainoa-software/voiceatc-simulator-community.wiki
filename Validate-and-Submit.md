# Validate and submit your change

Test your contribution before opening a pull request. This page covers file contributions;
website route contributions follow [[Routes]]. You do not need a PR to use [[Test Locally]].

## Prerequisites

Your files are saved in your fork's clone, on a branch for this change. You have recorded
their source evidence and checked the result in the game. Setup is in [[Getting Started]].

## Run the validators

Open PowerShell in the **community clone root**. Run the hierarchy check, then the rows
for the files you changed. These commands validate without writing generated manifests.

| You edited | Run |
|---|---|
| Any hierarchy-based content | `python tools/content_hierarchy.py --validate-only` |
| `runway_configs.json` | `python tools/runway_configs_manifest.py --validate-only` |
| `procedure_options.json` | `python tools/procedure_options_manifest.py --validate-sources` |
| `constraints.json` | `python tools/constraints_manifest.py --validate-sources` |
| `visual_procedures.json` | `python tools/visual_procedures_manifest.py --validate-sources` |
| `visual_go_arounds.json` | `python tools/visual_go_arounds_manifest.py --validate-sources` |
| `visual_sight_references.json` | `python tools/visual_sight_references_manifest.py --validate-sources` |
| `mva.json` | `python tools/mva_manifest.py --validate-only` |
| `misc_drawings.json` | `python tools/misc_drawings_manifest.py --validate-only` |
| Any of the three `sector_*.json` files | `python tools/sector_data_manifest.py --validate-only` |
| `colors.json`, `style.json`, regional `panels.json` | `python tools/color_profiles_manifest.py --validate-only` |
| Catalog skin | `python tools/skins_manifest.py --validate-only` |
| Any `panels.json` | `python tools/validate_skin.py "path/to/panels.json"` — replace the path |

Most commands scan all files of their type, not just your edited file. A success message
reports what was validated; its count changes as content grows. An error names a file or
field to fix. If it names untouched content, include the failure in your PR rather than
changing unrelated files or skipping the check. [[Troubleshooting]] covers common failures.

## Test in the game

Follow [[Test Locally]], then perform the behavior checks in your task guide. A validator
cannot certify chart accuracy, procedure availability in your AIRAC, or visual readability.

## Register a new terminal area or airport

Existing airports need no new registration. For a new terminal or an airport added beneath
one, create the source folders first. Run the following from the clone root, replacing the
example with the real parent terminal path:

```powershell
python tools/content_hierarchy.py --register K/KZAU/MKE_TMA
python tools/content_hierarchy.py --validate-only
```

The first command updates `documentation/content_hierarchy.json` from the airport folders
it finds. Review and include that registry change in your PR. The operational assignment
must be supported by official data. If the parent authority is unknown, ask a maintainer;
do not bypass the check with a fictional FIR or placeholder.

## What you do not need to do

- Do not commit generated files under `.voiceatc/`. CI maintains file hashes and indexes.
  For the indexed JSON types above, contributors use `--validate-sources`.
- Do not run Prettier or reformat unrelated data. CI normalises JSON after merge.
- Do not run one-off import/generation tools such as `generate_us_runway_configs.py`.
- Do not submit game-local override flags or the temporary display name from the tutorial.

## Submit

1. In GitHub Desktop, review the diff. Include only the intended source files and any
   required registry change. Keep related sector or visual companion files together.
2. Write a short commit summary describing the actual correction, then commit on your branch.
3. Publish/push that branch to your fork and choose **Create Pull Request**.
   The destination is `lainoa-software/voiceatc-simulator-community`, branch `main`.
4. Use a title such as `[ESSA] Fix runway flow names` or `[Skin] Add Harbour Blue`.
5. Explain what changed, cite the authoritative source and effective date, and list the
   commands and game checks performed. Include the game build/channel and AIRAC when relevant.
   For display changes, add a screenshot of your own in-game result.
6. Wait for a green required `validate` check and maintainer review. If asked to revise,
   edit and push to the same branch; the PR updates automatically.

Review has no promised turnaround. Approval does not override a failing required check.

## What the checks mean

The required **Validate Community Repository** job (`validate`) runs the repository tests,
content validators and release compatibility checks. Focused checks give more specific
feedback for runways, procedures, visuals, constraints, MVA, sectors, drawings, profiles,
skins and player routes. A skipped focused check is not evidence that a changed file passed.

You normally only need the relevant commands above locally. The complete automated suite
also runs in the PR; do not regenerate manifests to work around a source error.

## After merge

Accepted content must pass publication before players receive it. A merged PR is not itself
a downloaded release. Check the repository's publication workflow or the website receipt
where one exists. Downloads are also subject to the installed game's supported features.

Follow [[Test Locally#restore-ordinary-downloads]] to remove test overrides, then restart
the game online. Confirm the published result without the local copy masking it.

## Common mistakes

- Confusing local testing with registering or publishing an airport.
- Leaving out a companion file or new hierarchy registration.
- Committing generated indexes or unrelated reformatting.
- Citing no evidence for an aviation change.
- Leaving a local copy installed and mistaking it for the published update.

Return to [[Home]] or [[Troubleshooting]].

## AIRAC variants

See [[AIRAC Variants]] for complete Bundled/Latest replacements and matching-tier references.
