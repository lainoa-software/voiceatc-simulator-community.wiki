# Group ACC sectors

Use an ACC folder to group area-control sectors that are normally operated
together.

This page describes **repository folders**. Start at [[Home]] to choose a task,
use [[Content Hierarchy]] for placement, and [[Test Locally]] for game installation.
Creating folders does not create airport or procedure records in the game navdata.

## Prerequisites

- Create the parent [[FIR]] folder.
- Know the operational sector grouping you want to represent.

## Steps

1. Choose a short, recognizable name.
2. Include the ACC or FIR identifier.
3. Add the grouped sector identifiers when that improves clarity.
4. Put the terminal folders beneath the group. The three sector bundle files belong together at terminal scope.

Example:

```text
E/ES/ESAA/
└── ESMM_23W45/
    └── ESGG_TMA/
```

Here, `23`, `W`, and `45` identify sectors commonly grouped together.

> [!NOTE]
> This layer is optional, and there may be **at most one** of it. Amsterdam has
> none — `E/EH/EHAA/AMSTERDAM_TMA` puts the terminal area directly under the FIR.
> Two nested ACC folders are rejected.

## Validate

From the community clone root:

```powershell
python tools/content_hierarchy.py --validate-only
```

- Another contributor can identify the area from the folder name.
- There is only one ACC folder between the FIR and the terminal area.
- The terminal beneath the group contains its [[Sector Definitions]].
- Sector combinations in [[Sector Configurations]] use the same IDs.

Fix the named path or assignment on failure. Then follow the validator and in-game checks in the guide for the file you edited.

## Common mistakes

- Creating one folder for an entire country.
- Nesting a second ACC folder inside the first.
- Inventing sector IDs that do not exist in the definitions file.
- Using an operational grouping name without documenting its sectors.

Continue with [[Home]] to choose content, or [[Validate and Submit]] when ready.
