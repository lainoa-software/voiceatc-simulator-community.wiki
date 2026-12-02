# Validate and submit your change

Test your contribution before opening a pull request. This page covers file contributions;
website route contributions follow [[Routes]]. You do not need a PR to use [[Test Locally]].

## Prerequisites

Your files are saved in your fork's clone, on a branch for this change. You have recorded
their source evidence and checked the result in the game. Setup is in [[Getting Started]].

## Run the validators

Open PowerShell in the **community clone root** and run one command:

```powershell
python tools/validate_all.py
```

It runs every check of the required `validate` job on your pull request: the repository
tests, every content validator, and the release compatibility check. It reads its
commands from that job, so a local pass means the same checks pass in the PR. It takes
about 15 seconds and writes no generated manifests.

A passing run ends with a line such as `20/20 checks passed`. The number grows as checks
are added. A failing run prints `FAILED:` with the check's command, then the file or
field to fix. Each check scans all files of its type, not only your edited file. If a
failure names content you did not touch, include it in your PR rather than changing
unrelated files or skipping the check. [[Troubleshooting]] covers common failures.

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
- Do not run Prettier or reformat unrelated data. CI normalises JSON after merge.
- Do not submit game-local override flags or the temporary display name from the tutorial.

## Submit

1. In GitHub Desktop, review the diff. Include only the intended source files and any
   required registry change. Keep related sector or visual companion files together.
2. Write a short commit summary describing the actual correction, then commit on your branch.
3. Publish/push that branch to your fork and choose **Create Pull Request**.
   The destination is `lainoa-software/voiceatc-simulator-community`, branch `main`.
4. Use a title such as `[ESSA] Fix runway flow names` or `[KZAU] Add KMKE`.
5. Explain what changed, cite the authoritative source and effective date, and list the
   commands and game checks performed. Include the game build/channel and AIRAC when relevant.
   For display changes, add a screenshot of your own in-game result.
6. Wait for a green required `validate` check and maintainer review. If asked to revise,
   edit and push to the same branch; the PR updates automatically.

Review has no promised turnaround. Approval does not override a failing required check.

## What the checks mean

Every pull request runs one required job, **Validate Community Repository** (`validate`).
It runs the same checks as `python tools/validate_all.py`. When it fails, open the job log:
each failed step is named after the check, such as **Validate MVA files**, and prints the
same error you see locally. Do not regenerate manifests to work around a source error.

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
