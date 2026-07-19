# Configure runway flows

![Level: Core](https://img.shields.io/badge/level-core-blue)

Create `runway_configs.json` in an [[Airport]] folder to define the arrival and
departure runway combinations players can select.

## Prerequisites

- Know the airport ICAO code.
- Know the operational arrival and departure runway pairs.
- Use runway identifiers exactly as the game and navigation data use them.

## Schema

| Key | Type | Purpose |
|---|---|---|
| `airport` | string | Airport ICAO code |
| `runway_configs` | array | Available runway configurations |
| `id` | string | Short ID used by sectors and drawings |
| `name` | string | Player-facing configuration name |
| `arr` | string | Arrival runway |
| `dep` | string | Departure runway |

## Example

```json
{
  "airport": "LEPA",
  "runway_configs": [
    {
      "id": "WLR",
      "name": "PREFERENTIAL",
      "arr": "24L",
      "dep": "24R"
    },
    {
      "id": "ELR",
      "name": "NON PREFERENTIAL",
      "arr": "06L",
      "dep": "06R"
    }
  ]
}
```

## Steps

1. Copy a working `runway_configs.json`.
2. Set `airport` to the folder's ICAO code.
3. Give every configuration a unique, stable `id`.
4. Add a clear `name` for the session-selection screen.
5. Set one arrival and one departure runway.
6. Update files that reference the configuration ID.

## Validate

- Parse the file as JSON.
- Confirm every runway exists at the airport.
- Confirm each `id` is unique.
- Start a new session and select every listed configuration.
- Check that traffic uses the intended arrival and departure runways.

## Common mistakes

- Reusing one `id` for two flows.
- Swapping `arr` and `dep`.
- Renaming an ID without updating sector or drawing files.
- Adding runway prefixes such as `RW` when existing airport data uses `24L`.

Next: [[Procedure Options]].