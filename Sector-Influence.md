This file details which sectors controls which airports. The file should be named `sector_influence.json`.

The file should be formatted as follows:

`sector_influences` - Array of objects - Contains the following information:
* `sector_id` - String - ID of the sector. Must be defined in `sector_definitions.json`.
* `airports` - Array - All airports that the sector ever has anything to do with, even if it's just passing through.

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