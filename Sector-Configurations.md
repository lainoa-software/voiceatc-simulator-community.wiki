# Configure controller sector splits

![Level: Advanced](https://img.shields.io/badge/level-advanced-amber)

Create `sector_configs.json` to map defined sectors to controller frequencies
for each operating configuration.

Use real operational information. If the exact split is unknown, prefer a
simple documented grouping over invented complexity.

## Prerequisites

- Complete [[Sector Definitions]].
- Define referenced [[Runway Configs]].
- Know the sector combinations and frequencies.

## Schema

| Key | Type | Purpose |
|---|---|---|
| `sector_configs` | array | Available controller configurations |
| `sector_config_id` | string | Unique configuration ID |
| `runway_configs` | array | Runway-configuration IDs that use this split |
| `sectors` | array | Controller positions in this configuration |
| `sector_ids` | string or array | One or more IDs from `sector_definitions.json` |
| `frequency` | string | Frequency for that controller position |

## Example

```json
{
  "sector_configs": [
    {
      "sector_config_id": "1",
      "runway_configs": ["1", "2", "3"],
      "sectors": [
        {
          "sector_ids": ["E", "W", "S"],
          "frequency": "126.655"
        }
      ]
    },
    {
      "sector_config_id": "2",
      "runway_configs": ["1", "2", "3"],
      "sectors": [
        {
          "sector_ids": "E",
          "frequency": "126.655"
        },
        {
          "sector_ids": ["W", "S"],
          "frequency": "123.755"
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

## Validate

- Parse the file as JSON.
- Confirm every sector and runway-configuration ID exists.
- Confirm every active sector is covered once in each intended configuration.
- Start sessions with each applicable runway flow.
- Check displayed sectors and frequencies.

## Common mistakes

- Using a runway configuration's display name instead of its ID.
- Typing a sector ID that differs only by case.
- Assigning one sector to two frequencies in the same configuration.
- Omitting a sector from a split.

Next: [[Sector Influence]].