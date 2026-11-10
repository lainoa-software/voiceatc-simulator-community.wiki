# Add minimum vectoring altitudes

Create `mva.json` in a [[TMA]] folder to draw minimum vectoring altitude areas.
Use an authoritative AIP or controller chart.

> [!WARNING]
> An MVA is safety-critical reference data. Do not estimate boundaries or
> altitudes from a screenshot.

## Prerequisites

- Obtain the published MVA areas and altitudes.
- Convert every coordinate to decimal degrees.
- Confirm the airport ICAO code used by the file.

## Where the files go

Put `mva.json` in the repository **terminal folder**.
Example: `L/LE/LECB/LECB_E/PALMA_TMA/mva.json`.
When the source publishes one chart per airport, as France does, put each airport's `mva.json` in that airport's
folder instead, naming only that airport. Example: `L/LF/LFFF/PARIS_TMA/LFPG/mva.json`. An airport has one MVA file,
so it cannot also appear in the terminal folder's `mva.json`.
For a first test, copy it to `community\mva\local\<ICAO>.json`; see [[Test Locally#airport-drop-ins]].

## Example

One published area is shown to explain the structure. Use the full source file for an airport test so its other areas remain present.

[Source example](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/L/LE/LECB/LECB_E/PALMA_TMA/mva.json)

```json
{
  "airport": [
    "LEPA",
    "LEMH",
    "LEIB"
  ],
  "mva_areas": [
    {
      "area_id": "LEIB25",
      "minimum_altitude_ft": 3200,
      "polygon": [
        [38.981323333333, 0.94451916666667],
        [38.8494875, 0.91931166666667],
        [38.8494875, 0.91931166666667],
        [38.828674444444, 1.1967163888889],
        [38.828674444444, 1.1967163888889],
        [38.972290277778, 1.2083130555556],
        [38.972290277778, 1.2083130555556],
        [38.981323333333, 0.94451916666667]
      ],
      "labels": [
        {
          "text": "3200",
          "position": [38.917798888889, 1.0173036111111]
        },
        {
          "text": "3600",
          "position": [38.920653888889, 1.267225]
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

## Test locally

Follow [[Test Locally]] for installation and cleanup. Enable the MVA layer. Inspect the areas, label positions and full-feet altitudes at each served airport, including overlap boundaries.

## Validate

From the community clone root:

```powershell
python tools/mva_manifest.py --validate-only
```

- Check latitude/longitude order and signs.
- Confirm every polygon has at least three distinct points and closes.
- Draw the MVA layer in game.
- Compare boundaries, labels, and altitude values with the source chart.

A successful check reports validated content. If it fails, fix the named file/field; see [[Troubleshooting]].

## Submit

Follow [[Validate and Submit]]. Include the source evidence and what you checked in-game. Do not commit local test flags or generated manifests.

## Where the data comes from

For **United States** airports, use the FAA's AIXM MVA publication at
<https://aeronav.faa.gov/MVA_Charts/aixm/>. It holds one file per TRACON or
tower, named `<FACILITY>_MVA_FUS*.xml`.

> [!IMPORTANT]
> Take the **FUS3** variant of a facility's chart. A facility publishes several
> and they are not interchangeable.

`tools/faa_mva_aixm.py` converts a facility's AIXM file into `mva.json`, and its
`--check` confirms the game reads the same altitude as the chart everywhere.

Elsewhere, use the published AIP MVA chart or the controller chart for the
facility.

For **France**, the AIP publishes one vector chart per airport (`AD 2 <ICAO> MVA 01`).
`tools/aip_mva_chart.py` turns such a chart into `mva.json`.

The [MVA sources](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/MVA_SOURCES.md)
note lists the chart behind every generated file, how to rebuild it and the choices made.

When converting a chart:

- Keep the facility's whole chart, so the scope shows what the real one shows.
- Give every area one label, with the altitude in **full feet** (`3200`, not `32`).
- A source sector may contain a hole. Drop the hole and keep the outer ring
  **only** when a higher-altitude sector covers that hole. The game reads the
  highest altitude of every area covering a point, so the hole still resolves to
  the right figure. If a lower sector, or nothing, sits in the hole, cut the area
  into pieces without holes. Both tools do this for you.
- Never draw a lower area wholly inside a higher one, such as a control zone
  inside its TMA: the game reads the higher figure over it. Cut the lower area
  out of the higher one. The validator refuses such a file, and
  `python tools/mva_unhide.py <mva.json> --write` makes the cut for you.

Worked example in this repository: `KJFK`, `KLGA` and `KEWR`, all from N90 FUS3.

## Schema

| Key | Type | Purpose |
|---|---|---|
| `airport` | string or array | One airport ICAO code or several served codes |
| `airports` | array | Several ICAO codes, when one file serves a terminal group |
| `mva_areas` | array | MVA area definitions |
| `area_id` | string | Unique area identifier |
| `minimum_altitude_ft` | number | Minimum altitude in feet |
| `polygon` | array | `[latitude, longitude]` boundary points |
| `labels` | array | One or more displayed labels |
| `labels[].text` | string | Displayed altitude text |
| `labels[].position` | array | Label latitude and longitude |

## Common mistakes

- Swapping latitude and longitude.
- Omitting the final closing point.
- Putting `labels` in an object instead of an array.
- Entering flight levels where the schema expects feet.
- Using a variant other than FUS3 for a US facility.

Return to [[Home]] or [[Test Locally]].
