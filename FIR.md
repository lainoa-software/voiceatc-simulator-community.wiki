# Create an FIR folder

![Level: Beginner](https://img.shields.io/badge/level-new-green)

An FIR folder groups the control areas, terminal areas, and airports that belong
to one flight information region.

## Prerequisites

- Create the parent [[Region]] folder.
- Confirm the official FIR abbreviation.

## Steps

1. Create a folder named with the complete FIR abbreviation.
2. Keep separate FIRs in separate folders, even when they share a country.
3. Add [[ACC]] and [[TMA]] folders beneath the FIR as required.

Example:

```text
E/
└── ESAA/
    ├── ESMM_23W45/
    └── STOCKHOLM_TMA/
```

## Validate

- The folder identifies an FIR, not a country.
- Every child area belongs to that FIR.
- Spelling and capitalization match references from existing content.

## Common mistakes

- Combining all FIRs for one country.
- Using an airport ICAO code as the FIR name.
- Moving shared regional display settings into only one FIR by accident.

Next: create an [[ACC]] group or a [[TMA]].