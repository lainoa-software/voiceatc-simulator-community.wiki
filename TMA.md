# Create a TMA folder

![Level: Beginner](https://img.shields.io/badge/level-new-green)

A TMA folder holds terminal-area data that can affect several airports.

## Prerequisites

- Create the parent [[FIR]] folder.
- Confirm the TMA's published name and covered airports.

## Steps

1. Name the folder `<NAME>_TMA`.
2. Put shared terminal files in this folder.
3. Create one [[Airport]] folder for each airport-specific set.
4. Add sector and radar files only when data is available.

Example:

```text
ESAA/
└── STOCKHOLM_TMA/
    ├── mva.json
    ├── sector_definitions.json
    └── ESSA/
```

Other examples are `MADRID_TMA` and `AMSTERDAM_TMA`.

## Typical files

- [[MVA]]
- [[Misc Drawings]]
- [[Sector Definitions]]
- [[Sector Configurations]]
- [[Sector Influence]]
- TMA-specific [[Colours]] and [[Styles]]

## Validate

- Shared files apply to every intended airport.
- Airport-only files remain in the airport folder.
- The TMA name is clear and stable.

## Common mistakes

- Duplicating shared MVA or sector files in every airport.
- Placing an airport's procedure options at TMA level.
- Misspelling `_TMA`, which makes the hierarchy hard to scan.

Next: [[Airport]] or [[MVA]].