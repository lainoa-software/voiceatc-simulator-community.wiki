# Create an airport folder

![Level: Beginner](https://img.shields.io/badge/level-new-green)

An airport folder holds files that apply to one airport.

## Prerequisites

- Create the parent [[TMA]] folder.
- Confirm the airport's four-letter ICAO code.

## Steps

1. Create a folder named with the uppercase ICAO code.
2. Add only files that apply to that airport.
3. Copy a working nearby airport file when possible.
4. Change the top-level `airport` value to the same ICAO code.

Example:

```text
STOCKHOLM_TMA/
└── ESSA/
    ├── runway_configs.json
    ├── procedure_options.json
    └── constraints.json
```

Other valid folder names include `LEPA` and `LEMD`.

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