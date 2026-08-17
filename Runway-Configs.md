# Configure runway flows

![Level: Core](https://img.shields.io/badge/level-core-blue)

Create `runway_configs.json` in an [[Airport]] folder to define the arrival and
departure runway combinations players can select.

## Prerequisites

- Know the airport ICAO code.
- Know the operational arrival and departure runway pairs.
- Use runway identifiers exactly as the game and navigation data use them.

> [!WARNING]
> **Pad single-digit runway numbers: write `08L`, never `8L`.** The game compares
> your identifier against the navigation data, which is always padded, and it pads
> neither side first. An unpadded identifier matches no runway at all, so the
> configuration ends up empty and the session will not start. US charts publish
> them unpadded, which is the usual way this gets in.

## Schema

| Key | Type | Purpose |
|---|---|---|
| `airport` | string | Airport ICAO code |
| `runway_configs` | array | Available runway configurations |
| `id` | string | Short ID used by sectors and drawings |
| `name` | string | Player-facing configuration name |
| `arr` | string | Arrival runway or runways |
| `dep` | string | Departure runway or runways |

### More than one runway

`arr` and `dep` each take several runways when a configuration uses them at the
same time — a pair of parallels for arrivals, or a cross-runway departure
alongside the main one. Separate them with `/`:

```json
{ "id": "22SIM", "name": "22L/22R ARR, 22L + 31C DEP", "arr": "22L/22R", "dep": "22L/31C" }
```

A comma also works. Do not use this to list alternatives — every runway named
here is used at once, so a configuration meaning "22L *or* 22R" is two
configurations.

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

```text
python tools/runway_configs_manifest.py --validate-only
```

- Confirm every runway exists at the airport.
- Confirm each `id` is unique.
- Start a new session and select every listed configuration.
- Check that traffic uses the intended arrival and departure runways.

## Common mistakes

- Writing `8L` instead of `08L`, which yields a configuration with no runways.
- Reusing one `id` for two flows.
- Swapping `arr` and `dep`.
- Renaming an ID without updating sector or drawing files.
- Adding runway prefixes such as `RW` when existing airport data uses `24L`.
- Listing two runways in one configuration to mean "either one".

Next: [[Procedure Options]], or finish with [[Validate and Submit]].