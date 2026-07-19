# Link sectors to airports

![Level: Core](https://img.shields.io/badge/level-core-blue)

Create `sector_influence.json` to declare which airports can affect each sector.
Include airports whose traffic merely passes through.

## Prerequisites

- Complete [[Sector Definitions]].
- List every airport whose routes cross or touch each sector.

## Schema

| Key | Type | Purpose |
|---|---|---|
| `sector_influences` | array | Sector-to-airport mappings |
| `sector_id` | string | ID from `sector_definitions.json` |
| `airports` | array | Airport ICAO codes relevant to the sector |

## Example

```json
{
  "sector_influences": [
    {
      "sector_id": "E",
      "airports": ["ESSA", "ESSB", "ESOW"]
    },
    {
      "sector_id": "W",
      "airports": ["ESSA", "ESSB", "ESOW"]
    },
    {
      "sector_id": "S",
      "airports": ["ESSB", "ESOW"]
    }
  ]
}
```

## Steps

1. Add one row for each sector ID.
2. Add every airport controlled by that sector.
3. Add airports whose arrivals or departures pass through it.
4. Keep airport codes uppercase.

## Validate

- Parse the file as JSON.
- Confirm every sector ID exists.
- Confirm every airport code is valid.
- Test arrivals and departures for each listed airport.
- Check that relevant traffic appears in the intended sector.

## Common mistakes

- Listing only airports physically inside the sector.
- Omitting overflight or transition traffic.
- Using IATA instead of ICAO airport codes.
- Renaming a sector definition without updating this file.

Next: [[Sector Configurations]].