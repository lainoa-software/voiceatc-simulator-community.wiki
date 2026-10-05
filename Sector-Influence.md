# Link sectors to airports

Create `sector_influence.json` to declare the airports whose traffic belongs to each sector.
Use the sourced operational responsibility; a boundary crossing or geographic overlap alone
does not assign an airport to a controller.

## Prerequisites

- Complete [[Sector Definitions]].
- Establish the airports the represented controller actually owns.

## Where the files go

Put `sector_influence.json` in the repository **terminal folder**, beside the other two sector files.
Example: `E/EG/EGTT/LONDON_TMA/sector_influence.json`.
Copy the bundle to `community\sector_data\<scope>\` for testing, with the global override active. See [[Test Locally#repository-layout-datasets-and-sectors]].

## Example

This is one file from the London bundle. Copy all three sibling sector files together; the examples on the three sector pages come from the same bundle.

[Source example](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/E/EG/EGTT/LONDON_TMA/sector_influence.json)

```json
{
  "sector_influences": [
    {
      "sector_id": "EGLLINT27",
      "airports": [
        "EGLL",
        "EGWU"
      ]
    }
  ]
}
```

## Steps

1. Add one row for each sector ID.
2. List the airports whose traffic the sector owns.
3. Keep ICAO codes uppercase and consistent with the terminal registry.
4. Check the related configuration and definitions together.

## Test locally

Follow [[Test Locally]] for installation and cleanup. Check intended airports are available for the sector configuration and their traffic is assigned as intended. Also check that an unrelated nearby airport is not added merely by geographic overlap.

## Validate

From the community clone root:

```powershell
python tools/sector_data_manifest.py --validate-only
```

- Parse the file as JSON.
- Confirm every sector ID exists.
- Confirm every airport code is valid.
- Test arrivals and departures for each listed airport.
- Check that relevant traffic appears in the intended sector.

A successful check reports validated content. If it fails, fix the named file/field; see [[Troubleshooting]].

## Submit

Follow [[Validate and Submit]]. Include the source evidence and what you checked in-game. Do not commit local test flags or generated manifests.

## Schema

| Key | Type | Purpose |
|---|---|---|
| `sector_influences` | array | Sector-to-airport mappings |
| `sector_id` | string | ID from `sector_definitions.json` |
| `airports` | array | Airport ICAO codes relevant to the sector |

## Common mistakes

- Inferring airport ownership solely from a polygon crossing.
- Using IATA instead of ICAO codes.
- Renaming a sector without updating its references.

Return to [[Home]] or [[Test Locally]].
