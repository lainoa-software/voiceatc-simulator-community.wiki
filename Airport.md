# Create an airport folder

An airport folder holds files that apply to one airport.

This page describes **repository folders**. Start at [[Home]] to choose a task,
use [[Content Hierarchy]] for placement, and [[Test Locally]] for game installation.
Creating folders does not create airport or procedure records in the game navdata.

## Prerequisites

- Create the parent [[TMA]] folder.
- Confirm the airport's four-letter ICAO code.

## Steps

1. Create a folder named with the uppercase ICAO code.
2. Register the airport (see below).
3. Add only files that apply to that airport.
4. Copy a working nearby airport file when possible.
5. Change the top-level `airport` value to the same ICAO code.

Example:

```text
E/ES/ESAA/ESOS_Y/ESOS_APP/
└── ESSA/
    ├── runway_configs.json
    ├── procedure_options.json
    └── constraints.json
```

Other valid folder names include `LEPA`, `LEMD` and `KORD`.

## Register the airport

Registration is required for a new repository airport/terminal before submission, not for a local drop-in.
Follow [[Validate and Submit#register-a-new-terminal-area-or-airport]] for the single maintained command and review checklist.

## Airport tasks

- Define operating flows: [[Runway Configs]].
- Control which procedures can spawn: [[Procedure Options]].
- Correct procedure restrictions: [[Constraints]].
- Add a sourced named visual approach and companions: [[Visual Procedures]].
- Choose what the radar map shows: [[Map Display]].

## Validate

From the community clone root:

```powershell
python tools/content_hierarchy.py --validate-only
```

- The folder is exactly four uppercase letters.
- Every file's `airport` value matches the folder.
- Runway and procedure identifiers exist for the applicable AIRAC.
- The airport opens in game without a new content error.

Fix the named path or assignment on failure. Then follow the validator and in-game checks in the guide for the file you edited.

## Common mistakes

- Using an IATA code such as `ARN` instead of `ESSA`.
- Copying a file and leaving the old airport code inside it.
- Putting shared TMA sector geometry in the airport folder.

Continue with [[Home]] to choose content, or [[Validate and Submit]] when ready.
