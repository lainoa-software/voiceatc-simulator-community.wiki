# Create a TMA folder

A TMA folder holds terminal-area data shared across its airports.

## Example

```text
E/EH/EHAA/
└── AMSTERDAM_TMA/
    ├── mva.json
    ├── sector_definitions.json
    ├── tma_definitions.json
    ├── tma_layout.json
    └── EHAM/
```

## Typical files

- [[MVA]] (`mva.json`)
- [[Misc Drawings]] (`misc_drawings.json`)
- [[Sector Definitions]] (`sector_definitions.json`)
- [[TMA Definitions]] (`tma_definitions.json`)
- [[TMA Layout]] (`tma_layout.json`)
- [[TMA Coordination]] (`tma_coordination.json`)
- [[Map Display]] (`map_display.json`)
- TMA-specific [[Colours]] and [[Styles]]

## Validate

From the community clone root:

```powershell
python tools/content_hierarchy.py --validate-only
```

Continue with [[Home]] or [[Validate and Submit]].
