# Group ACC sectors and unit containers

An optional unit container folder beneath a FIR/ARTCC folder groups terminal folders belonging to an operational unit defined in the FIR's `acc_definitions.json` (for example `L/LE/LECB/LECP/PALMA_TMA` for unit `LECP` / `LECP_CTR`).

## Example

```text
L/LE/LECB/
├── acc_definitions.json
├── acc_layout.json
├── LECP/
│   └── PALMA_TMA/
└── LECL/
    └── VALENCIA_TMA/
```

## Validate

From the community clone root:

```powershell
python tools/content_hierarchy.py --validate-only
```

See [[ACC Definitions]], [[ACC Layout]], and [[ACC Coordination]].
