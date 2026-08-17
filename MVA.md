# Add minimum vectoring altitudes

![Level: Advanced](https://img.shields.io/badge/level-advanced-amber)

Create `mva.json` in a [[TMA]] folder to draw minimum vectoring altitude areas.
Use an authoritative AIP or controller chart.

> [!WARNING]
> An MVA is safety-critical reference data. Do not estimate boundaries or
> altitudes from a screenshot.

## Prerequisites

- Obtain the published MVA areas and altitudes.
- Convert every coordinate to decimal degrees.
- Confirm the airport ICAO code used by the file.

## Where the data comes from

For **United States** airports, use the FAA's AIXM MVA publication at
<https://aeronav.faa.gov/MVA_Charts/aixm/>. It holds one file per TRACON or
tower, named `<FACILITY>_MVA_FUS*.xml`.

> [!IMPORTANT]
> Take the **FUS3** variant of a facility's chart. A facility publishes several
> and they are not interchangeable.

Elsewhere, use the published AIP MVA chart or the controller chart for the
facility.

When converting a facility file:

- Keep only the sectors that cover the playable terminal area.
- Give every area one label, with the altitude in **full feet** (`3200`, not `32`).
- A source sector may contain a hole. Drop the hole and keep the outer ring
  **only** when a higher-altitude sector covers that hole. The game reads the
  highest altitude of every area covering a point, so the hole still resolves to
  the right figure. If nothing covers it, the hole matters — split the area.

Worked examples in this repository: `KJFK` from `KJFKAPP`, and `KLGA` from
`KLGAAPP`, both from N90 FUS3.

## Schema

| Key | Type | Purpose |
|---|---|---|
| `airport` | string | Airport ICAO code |
| `airports` | array | Several ICAO codes, when one file serves a terminal group |
| `mva_areas` | array | MVA area definitions |
| `area_id` | string | Unique area identifier |
| `minimum_altitude_ft` | number | Minimum altitude in feet |
| `polygon` | array | `[latitude, longitude]` boundary points |
| `labels` | array | One or more displayed labels |
| `labels[].text` | string | Displayed altitude text |
| `labels[].position` | array | Label latitude and longitude |

## Example

```json
{
  "airport": "LEPA",
  "mva_areas": [
    {
      "area_id": "LECP3",
      "minimum_altitude_ft": 3200,
      "polygon": [
        [40.09063889, 4.14497222],
        [40.07008333, 4.06958333],
        [40.01175, 3.98163889],
        [39.92002778, 4.02852778],
        [39.88497222, 4.14561111],
        [39.90869444, 4.16480556],
        [39.92111111, 4.19472222],
        [39.92205556, 4.22302778],
        [40.01986111, 4.23338889],
        [40.09063889, 4.14497222]
      ],
      "labels": [
        {
          "text": "3200",
          "position": [40.00672226, 4.08796625]
        }
      ]
    },
    {
      "area_id": "LECP4",
      "minimum_altitude_ft": 2700,
      "polygon": [
        [40.09616667, 4.25108333],
        [40.20013889, 4.24391667],
        [40.19958333, 4.17408333],
        [40.19172222, 4.11197222],
        [40.16158333, 4.00888889],
        [40.11472222, 3.92227778],
        [40.06933333, 3.86805556],
        [40.05583333, 3.85194444],
        [39.97841667, 3.80455556],
        [39.77041667, 4.16891667],
        [39.88825, 4.43025],
        [40.09616667, 4.25108333]
      ],
      "labels": [
        {
          "text": "2700",
          "position": [39.99478347, 3.90619976]
        }
      ]
    }
  ]
}
```

## Steps

1. Add one object for each published MVA area.
2. Give every object a unique `area_id`.
3. Enter the altitude in feet.
4. Trace the polygon in order.
5. Repeat the first point at the end to close the polygon.
6. Place at least one readable label inside the area.

## Validate

```text
python tools/mva_manifest.py --validate-only
```

- Check latitude/longitude order and signs.
- Confirm every polygon has at least three distinct points and closes.
- Draw the MVA layer in game.
- Compare boundaries, labels, and altitude values with the source chart.

## Common mistakes

- Swapping latitude and longitude.
- Omitting the final closing point.
- Putting `labels` in an object instead of an array.
- Entering flight levels where the schema expects feet.
- Using a variant other than FUS3 for a US facility.

Next: [[Misc Drawings]] or [[Sector Definitions]]. Finish with
[[Validate and Submit]].