# Your first contribution

This exercise changes a runway configuration's display name at Palma (LEPA).
It proves that your local file is loaded without inventing new operating rules.
The temporary name is for practice; do not submit it as a real airport correction.

## Before you start

Complete [[Getting Started]], launch the game once to create its data directory,
and confirm LEPA is available. Close the game before installing the test copy.

## Edit one value

1. In your clone, open `L/LE/LECB/LECB_E/PALMA_TMA/LEPA/runway_configs.json`.
2. Find the configuration whose `id` is `WLR`.
3. Change only its `name` from `PREFERENTIAL` to `LOCAL TEST - PREFERENTIAL`.
   Keep the airport, configuration ID and runways unchanged.
4. Save the file. From the clone root run:

```powershell
python tools/runway_configs_manifest.py --validate-only
```

The command should report validated runway configuration files. If it prints an error,
fix the named problem before continuing; the exact count can change as airports are added.

## Install and check

From the same PowerShell window:

```powershell
$testFolder = Join-Path $env:APPDATA 'VoiceATCSimulator/community/runway_configs/local'
New-Item -ItemType Directory -Force -Path $testFolder
Copy-Item -LiteralPath 'L/LE/LECB/LECB_E/PALMA_TMA/LEPA/runway_configs.json' -Destination (Join-Path $testFolder 'LEPA.json') -Confirm
```

If you already have a `LEPA.json` there, save a backup outside the game directory before
replacing it. Confirm the copy only after checking that existing file.

Restart the game, select LEPA in New Session, and open the runway configuration selector.
**Expected:** `LOCAL TEST - PREFERENTIAL` appears and still uses 24L for arrivals and
24R for departures. The **Community procedures** label is unrelated to this check.

This drop-in needs neither hierarchy registration nor the global local-override switch.
See [[Test Locally]] for other file types and [[Troubleshooting]] if it does not appear.

## Finish the exercise

Close the game, move your test `LEPA.json` out of the local folder, and restore any
previous local copy. Change the display name back in your clone. Restart and confirm
the ordinary name returns. Do not discard any unrelated work in your clone.

For your actual contribution, make the chart-backed change, repeat the validation and
in-game check, then follow [[Validate and Submit]].

## If your airport is new to the repository

Find its real parent terminal area using [[Content Hierarchy]]. Add the airport folder
and the files you actually need. Before submitting, register that parent terminal area
with the command in [[Validate and Submit#register-a-new-terminal-area-or-airport]].

Registration belongs to the repository contribution. You can test your airport's
runway-config drop-in first, provided the airport and runways exist in your game's navdata.
Creating a community folder does not add missing navdata to the simulator.
