# Define sector volumes

![Level: Advanced](https://img.shields.io/badge/level-advanced-amber)

Create `sector_definitions.json` to define each controller sector's horizontal
boundary and vertical limits. Use an authoritative AIP or sector source.

## Prerequisites

- Obtain sector polygons and vertical limits.
- Convert coordinates to decimal latitude and longitude.
- Choose stable sector IDs for configuration and influence files.

## Schema

| Key | Type | Purpose |
|---|---|---|
| `sector_definitions` | array | Sector-volume definitions |
| `sector_id` | string | ID referenced by other sector files |
| `lower_limit` | number | Lower limit in feet |
| `higher_limit` | number | Upper limit in feet |
| `polygon` | array | `[latitude, longitude]` boundary points |

A sector ID may appear in several rows when the sector has different horizontal
boundaries at different altitude bands.

## Example

```json
{
  "sector_definitions": [
    {
      "sector_id": "E",
      "lower_limit": 2000,
      "higher_limit": 19500,
      "polygon": [
        [60.022777777778, 18.740277777778],
        [59.882777777778, 18.846944444444],
        [59.682777777778, 18.996388888889],
        [59.538888888889, 18.836111111111],
        [59.213333333333, 18.479722222222],
        [59.347777777778, 17.964166666667],
        [59.404444444444, 17.852222222222],
        [59.65, 17.936666666667],
        [59.890555555556, 18.025833333333],
        [60.022777777778, 18.740277777778]
      ]
    },
    {
      "sector_id": "E",
      "lower_limit": 6500,
      "higher_limit": 19500,
      "polygon": [
        [59.404444444444, 17.852222222222],
        [59.347777777778, 17.964166666667],
        [59.213333333333, 18.479722222222],
        [59.013055555556, 18.136666666667],
        [59.249444444444, 17.797777777778],
        [59.404444444444, 17.852222222222]
      ]
    },
    {
      "sector_id": "S",
      "lower_limit": 2000,
      "higher_limit": 6500,
      "polygon": [
        [59.404444444444, 17.852222222222],
        [59.347777777778, 17.964166666667],
        [59.213333333333, 18.479722222222],
        [59.013055555556, 18.136666666667],
        [59.249444444444, 17.797777777778],
        [59.404444444444, 17.852222222222]
      ]
    },
    {
      "sector_id": "S",
      "lower_limit": 2000,
      "higher_limit": 10500,
      "polygon": [
        [59.249444444444, 17.746666666667],
        [59.249444444444, 17.797777777778],
        [59.013055555556, 18.136666666667],
        [58.616388888889, 17.456944444444],
        [58.966111111111, 17.407777777778],
        [58.975833333333, 17.26],
        [58.975833333333, 17.26],
        [59.0125, 16.711111111111],
        [59.161944444444, 16.789444444444],
        [59.283888888889, 16.858611111111],
        [59.283888888889, 16.858611111111],
        [59.249444444444, 17.746666666667]
      ]
    }
  ]
}
```

## Steps

1. Add one row for each distinct three-dimensional volume.
2. Reuse `sector_id` only when the rows are parts of the same operational sector.
3. Enter lower and upper limits in feet.
4. Trace each polygon in order.
5. Repeat the first coordinate at the end.

## Validate

- Parse the file as JSON.
- Confirm every lower limit is below its upper limit.
- Confirm every polygon closes and has at least three distinct points.
- Check coordinate order, signs, and shared boundaries.
- Load the sector in game and inspect its horizontal and vertical coverage.

## Common mistakes

- Treating flight levels as feet without conversion.
- Swapping latitude and longitude.
- Leaving gaps or overlaps between adjacent altitude bands.
- Renaming a sector without updating configurations and influence.

Next: [[Sector Configurations]] and [[Sector Influence]].