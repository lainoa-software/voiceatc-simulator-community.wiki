# Configure controller sector splits

Create `sector_configs.json` to map defined sectors to controller frequencies
for each operating configuration.

Use real operational information. If the exact split is unknown, prefer a
simple documented grouping over invented complexity.

## Prerequisites

- Complete [[Sector Definitions]].
- Define referenced [[Runway Configs]].
- Know the sector combinations and frequencies.

## Where the files go

Put `sector_configs.json` in the repository **terminal folder**, beside the other two sector files.
Example: `E/EG/EGTT/LONDON_TMA/sector_configs.json`.
Copy the bundle to `community\sector_data\<scope>\` for testing, with the global override active. See [[Test Locally#repository-layout-datasets-and-sectors]].

## Example

This is one file from the London bundle. Copy all three sibling sector files together; the examples on the three sector pages come from the same bundle.

[Source example](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/E/EG/EGTT/LONDON_TMA/sector_configs.json)

```json
{
  "sector_configs": [
    {
      "sector_config_id": "1",
      "runway_configs": [
        "27"
      ],
      "sectors": [
        {
          "sector_ids": "EGLLINT27",
          "frequency": "119.730"
        }
      ]
    }
  ]
}
```

## Steps

1. Add a unique `sector_config_id`.
2. List the runway configuration IDs for which it is valid.
3. Add one `sectors` row per controller position.
4. Group sector IDs under the frequency that controls them.
5. Add alternate configurations for different splits.

## Test locally

Follow [[Test Locally]] for installation and cleanup. Select every intended runway flow and sector split. Confirm the available positions, grouping and frequencies match your definitions.

## Validate

From the community clone root:

```powershell
python tools/sector_data_manifest.py --validate-only
```

- Parse the file as JSON.
- Confirm every sector and runway-configuration ID exists.
- Confirm every active sector is covered once in each intended configuration.
- Start sessions with each applicable runway flow.
- Check displayed sectors and frequencies.

A successful check reports validated content. If it fails, fix the named file/field; see [[Troubleshooting]].

## Submit

Follow [[Validate and Submit]]. Include the source evidence and what you checked in-game. Do not commit local test flags or generated manifests.

## Schema

| Key | Type | Purpose |
|---|---|---|
| `sector_configs` | array | Available controller configurations |
| `sector_config_id` | string | Unique configuration ID |
| `runway_configs` | array | Runway-configuration IDs that use this split |
| `sectors` | array | Controller positions in this configuration |
| `sector_ids` | string or array | One or more IDs from `sector_definitions.json` |
| `frequency` | string | Frequency for that controller position |

## Common mistakes

- Using a runway configuration's display name instead of its ID.
- Typing a sector ID that differs only by case.
- Assigning one sector to two frequencies in the same configuration.
- Omitting a sector from a split.

Return to [[Home]] or [[Test Locally]].
