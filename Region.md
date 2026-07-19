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
3. Create the [[FIR]] folder inside it.
4. Add regional [[Colours]] or [[Styles]] only when they should apply to every
   child area.

For `ESAA`, use:

```text
E/
└── ESAA/
```

## Validate

- The region name is one uppercase letter.
- The child folder uses the complete FIR abbreviation.
- Regional display files do not unintentionally override unrelated areas.

## Common mistakes

- Naming the region after a country.
- Using the first letter of the airport code instead of the FIR code.
- Putting airport files directly in the region folder.

Next: [[FIR]].