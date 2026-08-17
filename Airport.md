# Create an airport folder

![Level: Beginner](https://img.shields.io/badge/level-new-green)

An airport folder holds files that apply to one airport.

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

Every airport is listed in `documentation/content_hierarchy.json` against the
terminal area that contains it. Create the folder first, then run the tool for
its parent terminal area:

```text
python tools/content_hierarchy.py --register K/KZAU/MKE_TMA
```

It rewrites that terminal area's line to include every airport folder it finds,
so the same command works whether the terminal area is new or you are adding an
airport to an existing one. Skip it and the `Validate Content Hierarchy` check
fails on your pull request. Details: [[Validate and Submit]].

## Airport tasks

- Define operating flows: [[Runway Configs]].
- Control which procedures can spawn: [[Procedure Options]].
- Correct procedure restrictions: [[Constraints]].

## Validate

- The folder is exactly four uppercase letters.
- Every file's `airport` value matches the folder.
- Runway and procedure identifiers exist for the applicable AIRAC.
- The airport opens in game without a new content error.

## Common mistakes

- Using an IATA code such as `ARN` instead of `ESSA`.
- Copying a file and leaving the old airport code inside it.
- Putting shared TMA sector geometry in the airport folder.

Next: [[Runway Configs]].