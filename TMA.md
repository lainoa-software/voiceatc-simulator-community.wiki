# Create a TMA folder

A TMA folder holds terminal-area data that can affect several airports.

This page describes **repository folders**. Start at [[Home]] to choose a task,
use [[Content Hierarchy]] for placement, and [[Test Locally]] for game installation.
Creating folders does not create airport or procedure records in the game navdata.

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
    ├── tma_structure.json
    └── EHAM/
```

One terminal folder often serves several airports. `ESOS_APP` covers `ESSA`,
`ESSB` and `ESOW`; `MADRID_TMA` covers six.

By convention almost every terminal folder ends in `_TMA`; a couple use `_APP` or
`_TERMINAL` where that matches local usage. Follow the neighbours.

## Register the folder

Registration is required for a new repository airport/terminal before submission, not for a local drop-in.
Follow [[Validate and Submit#register-a-new-terminal-area-or-airport]] for the single maintained command and review checklist.

## Typical files

- [[MVA]]
- [[Misc Drawings]]
- [[Sector Definitions]]
- [[TMA Structure]]
- [[TMA Coordination]]
- TMA-specific [[Colours]] and [[Styles]]

## Validate

From the community clone root:

```powershell
python tools/content_hierarchy.py --validate-only
```

- Shared files apply to every intended airport.
- Airport-only files remain in the airport folder.
- The TMA name is clear and stable.

Fix the named path or assignment on failure. Then follow the validator and in-game checks in the guide for the file you edited.

## Common mistakes

- Adding the folder without registering it.
- Duplicating shared MVA or sector files in every airport.
- Placing an airport's procedure options at TMA level.
- Misspelling `_TMA`, which makes the hierarchy hard to scan.

Continue with [[Home]] to choose content, or [[Validate and Submit]] when ready.
