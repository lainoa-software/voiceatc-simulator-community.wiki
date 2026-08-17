# Create a region folder

![Level: Beginner](https://img.shields.io/badge/level-new-green)

A region is the first level of the community-content hierarchy. Name it after
the first letter of the FIR ICAO code.

## Prerequisites

- Know the FIR ICAO code.
- Start from the community repository's content root.

## Steps

1. Take the first letter of the FIR code.
2. Create a folder with that one uppercase letter.
3. Create a nationality folder inside it — see below.
4. Create the [[FIR]] folder inside that.
5. Add regional [[Colours]] or [[Styles]] only when they should apply to every
   child area.

## The nationality folder

Between the region letter and the FIR sits a two-letter nationality folder, taken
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

- The region name is one uppercase letter.
- Outside the United States, a two-letter nationality folder sits below it.
- The FIR folder uses the complete FIR abbreviation.
- Regional display files do not unintentionally override unrelated areas.

## Common mistakes

- Naming the region after a country.
- Omitting the nationality folder outside the United States.
- Adding a nationality folder to a US path.
- Using the first letter of the airport code instead of the FIR code.
- Putting airport files directly in the region folder.

Next: [[FIR]].