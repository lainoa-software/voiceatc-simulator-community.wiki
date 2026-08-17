# Create a TMA folder

![Level: Beginner](https://img.shields.io/badge/level-new-green)

A TMA folder holds terminal-area data that can affect several airports.

## Prerequisites

- Create the parent [[FIR]] folder.
- Confirm the TMA's published name and covered airports.

## Steps

1. Name the folder `<NAME>_TMA`.
2. Register the new folder (see below).
3. Put shared terminal files in this folder.
4. Create one [[Airport]] folder for each airport-specific set.
5. Add sector and radar files only when data is available.

Example:

```text
E/EH/EHAA/
└── AMSTERDAM_TMA/
    ├── mva.json
    ├── sector_definitions.json
    └── EHAM/
```

One terminal folder often serves several airports. `ESOS_APP` covers `ESSA`,
`ESSB` and `ESOW`; `MADRID_TMA` covers six.

By convention almost every terminal folder ends in `_TMA`; a couple use `_APP` or
`_TERMINAL` where that matches local usage. Follow the neighbours.

## Register the folder

A new terminal-area folder is not accepted until it is listed in
`documentation/content_hierarchy.json`. Create the folders first, then run:

```text
python tools/content_hierarchy.py --register K/KZAU/MKE_TMA
```

Use your own path in place of `K/KZAU/MKE_TMA`. The tool writes one line naming
the terminal area and the airports it found inside it. A maintainer checks that
line against published source data, which is why it is not inferred
automatically.

Skip this and the `Validate Content Hierarchy` check fails on your pull request.
Details: [[Validate and Submit]].

## Typical files

- [[MVA]]
- [[Misc Drawings]]
- [[Sector Definitions]]
- [[Sector Configurations]]
- [[Sector Influence]]
- TMA-specific [[Colours]] and [[Styles]]

## Validate

```text
python tools/content_hierarchy.py --validate-only
```

- Shared files apply to every intended airport.
- Airport-only files remain in the airport folder.
- The TMA name is clear and stable.

## Common mistakes

- Adding the folder without registering it.
- Duplicating shared MVA or sector files in every airport.
- Placing an airport's procedure options at TMA level.
- Misspelling `_TMA`, which makes the hierarchy hard to scan.

Next: [[Airport]] or [[MVA]].