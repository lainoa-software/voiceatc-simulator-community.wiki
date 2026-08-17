# Create an FIR folder

![Level: Beginner](https://img.shields.io/badge/level-new-green)

An FIR folder groups the control areas, terminal areas, and airports that belong
to one flight information region. In the United States this level is the ARTCC.

## Prerequisites

- Create the parent [[Region]] folder, and its nationality folder outside the
  United States.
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

- The folder identifies an FIR or ARTCC, not a country.
- Every child area belongs to that FIR.
- Spelling and capitalization match references from existing content.
- The name is a real FIR or ARTCC. Placeholders such as `EDXX` or `KXXX` are
  rejected.

## Common mistakes

- Combining all FIRs for one country.
- Placing the FIR directly under the region letter outside the United States.
- Using an airport ICAO code as the FIR name.
- Moving shared regional display settings into only one FIR by accident.

Next: create an [[ACC]] group or a [[TMA]].