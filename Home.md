# VoiceATC Simulator modding wiki

![Level: Beginner](https://img.shields.io/badge/level-new-green)

Use this wiki to add regional, sector, airport, and radar-display data to the
VoiceATC Simulator community repository.

> [!IMPORTANT]
> Copy an existing nearby region before starting from an empty folder. Keep the
> same hierarchy and change one file at a time.

## Before you start

You need:

- a text editor;
- basic JSON knowledge;
- authoritative aviation data for the area you model;
- a local clone or fork of the community repository;
- VoiceATC Simulator for an in-game check.

JSON does not allow comments or trailing commas. Coordinates use decimal
latitude and longitude in `[latitude, longitude]` order.

## Content hierarchy

```mermaid
flowchart TD
    R[Region] --> N[Nationality]
    N --> F[FIR]
    R --> F
    F --> A[ACC group]
    F --> T[TMA]
    T --> P[Airport]
    R --> C[Regional colours and styles]
    T --> S[Sector and radar data]
    P --> O[Runways, procedures, constraints]
```

| Level | Purpose | Start here |
|---|---|---|
| Region | One letter, from the FIR code | [[Region]] |
| Nationality | Two letters — used everywhere except the United States | [[Region]] |
| FIR | Flight information region or US ARTCC | [[FIR]] |
| ACC | Group of area-control sectors | [[ACC]] |
| TMA | Terminal-area data shared by airports | [[TMA]] |
| Airport | Airport-specific data | [[Airport]] |

Amsterdam is `E/EH/EHAA/AMSTERDAM_TMA/EHAM`. Stockholm adds an ACC group:
`E/ES/ESAA/ESOS_Y/ESOS_APP/ESSA`. Chicago is `K/KZAU/CHICAGO_ORD_TMA/KORD` —
United States paths go straight from the region letter to the ARTCC.

## Recommended workflow

1. Find the closest working example in the community repository.
2. Copy its folder structure.
3. Rename folders for your region, FIR, TMA, and airport.
4. Add the smallest useful file first.
5. Validate every JSON file with your editor or a JSON validator.
6. Start the game and inspect the affected airport or sector.
7. Check the log for rejected files, missing keys, or unknown identifiers.
8. Run the repository's validators and open a pull request:
   [[Validate and Submit]].

## Choose a task

- Configure airport flow: [[Runway Configs]] and [[Procedure Options]].
- Correct procedure restrictions: [[Constraints]].
- Draw terminal radar data: [[MVA]] and [[Misc Drawings]].
- Define controller airspace: [[Sector Definitions]], [[Sector Configurations]],
  and [[Sector Influence]].
- Match a radar display: [[Colours]] and [[Styles]].
- Check your work and submit it: [[Validate and Submit]].

## Validation checklist

- [ ] Every edited file parses as JSON.
- [ ] Folder names use the expected hierarchy.
- [ ] Airport codes, sector IDs, runway IDs, and configuration IDs match exactly.
- [ ] Coordinate polygons close cleanly and use the correct latitude/longitude order.
- [ ] A new terminal area or airport is registered — see [[Validate and Submit]].
- [ ] The target airport or sector loads without new errors.
- [ ] The result is checked in game, not only in a text editor.

## Common mistakes

- Using a country folder where an FIR folder is required.
- Copying an identifier but not its matching definition.
- Writing longitude before latitude.
- Using smart quotes copied from a document.
- Adding data from an old AIRAC without setting the applicable cycle.
- Adding a new terminal area or airport folder without registering it.

Continue with [[Region]] to create the directory structure, or open the page
for the file you need. When the data is written, finish with
[[Validate and Submit]].