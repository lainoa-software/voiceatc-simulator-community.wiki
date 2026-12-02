# Create an FIR folder

An FIR folder groups the control areas, terminal areas, and airports that belong
to one flight information region. In the United States this level is the ARTCC.

This page describes **repository folders**. Start at [[Home]] to choose a task,
use [[Content Hierarchy]] for placement, and [[Test Locally]] for game installation.
Creating folders does not create airport or procedure records in the game navdata.

## Prerequisites

- Create or reuse the parent [[Region]] and any registered nationality layer.
- Confirm the official FIR or ARTCC abbreviation.

## Steps

1. Create a folder named with the complete FIR or ARTCC abbreviation.
2. Keep separate FIRs in separate folders, even when they share a country.
3. Add [[ACC]] and [[TMA]] folders beneath the FIR as required.

Example:

```text
E/
└── ES/
    └── ESAA/
        ├── ESMM_23W45/
        └── ESOS_Y/
```

A United States ARTCC has no nationality folder above it:

```text
K/
└── KZAU/
    ├── CHICAGO_ORD_TMA/
    └── CHICAGO_MDW_TMA/
```

## Validate

From the community clone root:

```powershell
python tools/content_hierarchy.py --validate-only
```

- The folder identifies an FIR or ARTCC, not a country.
- Every child area belongs to that FIR.
- Spelling and capitalization match references from existing content.
- The name is a real FIR or ARTCC. Placeholders such as `EDXX` or `KXXX` are
  rejected.

Fix the named path or assignment on failure. Then follow the validator and in-game checks in the guide for the file you edited.

## Common mistakes

- Combining all FIRs for one country.
- Inventing a hierarchy that disagrees with the registered scope.
- Using an airport ICAO code as the FIR name.
- Moving shared regional display settings into only one FIR by accident.

Continue with [[Home]] to choose content, or [[Validate and Submit]] when ready.
