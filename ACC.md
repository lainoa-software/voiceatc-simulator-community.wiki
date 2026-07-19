# Group ACC sectors

![Level: Core](https://img.shields.io/badge/level-core-blue)

Use an ACC folder to group area-control sectors that are normally operated
together.

## Prerequisites

- Create the parent [[FIR]] folder.
- Know the operational sector grouping you want to represent.

## Steps

1. Choose a short, recognizable name.
2. Include the ACC or FIR identifier.
3. Add the grouped sector identifiers when that improves clarity.
4. Keep the sector files for that grouping inside the folder.

Example:

```text
ESAA/
└── ESMM_23W45/
```

Here, `23`, `W`, and `45` identify sectors commonly grouped together.

## Validate

- Another contributor can identify the area from the folder name.
- Each referenced sector exists in [[Sector Definitions]].
- Sector combinations in [[Sector Configurations]] use the same IDs.

## Common mistakes

- Creating one folder for an entire country.
- Inventing sector IDs that do not exist in the definitions file.
- Using an operational grouping name without documenting its sectors.

Next: [[Sector Definitions]].