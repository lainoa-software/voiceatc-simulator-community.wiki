# Create a region folder

A region is the first level of the community-content hierarchy. Name it after
the first letter of the FIR ICAO code.

This page describes **repository folders**. Start at [[Home]] to choose a task,
use [[Content Hierarchy]] for placement, and [[Test Locally]] for game installation.
Creating folders does not create airport or procedure records in the game navdata.

## Prerequisites

- Know the FIR ICAO code.
- Start from the community repository's content root.

## Steps

1. Take the first letter of the FIR code.
2. Create a folder with that one uppercase letter.
3. Reuse the nationality layer where the registered hierarchy has one — see below.
4. Create the [[FIR]] folder inside that.
5. Add regional [[Colours]] or [[Styles]] only when they should apply to every
   child area.

## The nationality folder

An optional two-letter nationality folder may sit between region and FIR, taken
from the first two letters of the FIR code. It exists so several FIRs in one
country can share colours and styles.

For `ESAA`, use:

```text
E/
└── ES/
    └── ESAA/
```

> [!IMPORTANT]
> **The United States is the exception.** A US path goes straight from `K` to the
> ARTCC, because a nationality folder would only repeat the region:
> `K/KZAU/`, never `K/KZ/KZAU/`.

Reuse the nationality folder that is already there rather than adding a second
one for the same country.

## Validate

From the community clone root:

```powershell
python tools/content_hierarchy.py --validate-only
```

- The region name is one uppercase letter.
- Where a nationality layer is used, its two-letter prefix matches the FIR.
- The FIR folder uses the complete FIR abbreviation.
- Regional display files do not unintentionally override unrelated areas.

Fix the named path or assignment on failure. Then follow the validator and in-game checks in the guide for the file you edited.

## Common mistakes

- Naming the region after a country.
- Changing an established nationality layer without checking the registry.
- Adding a nationality folder to a US path.
- Using the first letter of the airport code instead of the FIR code.
- Putting airport files directly in the region folder.

Continue with [[Home]] to choose content, or [[Validate and Submit]] when ready.
