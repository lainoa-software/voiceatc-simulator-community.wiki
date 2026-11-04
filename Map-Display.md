# Choose what the radar map shows

Create `map_display.json` in an [[Airport]] folder to pick the fixes, VORs and NDBs a
controller there expects on the scope, and which MAPS layers start on or off.

> [!NOTE]
> Map display is in closed-beta builds. Stable builds ignore this file.

## Prerequisites

- Know the airport's ICAO code.
- Have the charts for the procedures you take the points from.
- Know the point types. A list names fixes, VORs or NDBs, not runways or airports.

## Where the files go

Put `map_display.json` in the repository **airport folder**, after the terminal scope.
Example: `L/LE/LECB/LECB_W/BARCELONA_TMA/LEBL/map_display.json`.
The local test copy instead uses `community\map_display\local\<ICAO>.json`; see [[Test Locally#airport-drop-ins]].

## Example

```json
{
  "airport": "LEBL",
  "schema": 1,
  "notes": "Named fixes from the STAR and approach charts, AIRAC 2503.",
  "layers": { "VOR": true, "VOR Labels": true, "Low Airways": false },
  "ils_length_nm": 25,
  "fixes": ["RULOS", "SLL", { "ident": "TOTKI", "lat": 41.12, "lon": 1.89 }],
  "vors": ["BCN"],
  "ndbs": []
}
```

Worked examples:
[LEBL](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/L/LE/LECB/LECB_W/BARCELONA_TMA/LEBL/map_display.json)
curates its points, and
[LEMD](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/L/LE/LECM/LECM_R2/MADRID_TMA/LEMD/map_display.json)
sets only layers and the ILS length.

## Steps

1. Copy an example into the airport folder and change `airport` to match the folder name.
2. List what the airport's approach scope really shows: the fixes named on its STARs,
   approaches and SID exits, and the navaids those procedures use.
3. Leave out coded RNAV points, for example `BL459`, unless a controller there refers to them.
4. Say where the list comes from in `notes`: the charts or the navdata cycle.
5. Set only the `layers` the airport needs.

## Test locally

Copy the file to `community\map_display\local\<ICAO>.json`, then restart the game. See [[Test Locally#airport-drop-ins]].

- Open the airport and open the MAPS menu. The FIX row shows **CUR / ALL**.
- On CUR, check that the listed points draw at every zoom level.
- On ALL, check that every waypoint draws as usual.
- Check that the layers you set start on or off. If you already changed a MAPS layer at
  this airport, your saved choice wins over the file.

## Validate

From the community clone root:

```powershell
python tools/map_display_manifest.py --validate-sources
python tools/content_hierarchy.py --validate-only
```

A successful check reports validated content. It checks the file's shape, not whether
each ident exists: the game skips an ident it cannot find, so a typo hides one point
and does not break the airport. Check your list in game.

## Submit

Follow [[Validate and Submit]]. Include the source evidence and what you checked in-game. Do not commit local test flags or generated manifests.

## Schema

A file needs `layers`, `ils_length_nm` or at least one list.

| Key | Type | Purpose |
|---|---|---|
| `airport` | string | Airport ICAO code. It must match the folder name. |
| `schema` | number | Optional. Must be `1`. |
| `notes` | string | Optional. Free text for reviewers. |
| `layers` | object | Optional. MAPS layer name to `true` or `false`. |
| `ils_length_nm` | number | Optional. How far the ILS lines reach from the runway: a whole number of NM from 1 to 50. The game's default is 20. Older game builds ignore this key. |
| `fixes`, `vors`, `ndbs` | list | Optional. The points of that type to draw. Leaving a list out keeps that type as it is. An empty list hides that type. |

**Layer names**, not case-sensitive: `VOR`, `VOR Labels`, `NDB`, `NDB Labels`, `FIX`,
`FIX Labels`, `Low Airways`, `High Airways`, `GEO` (also sets its three children),
`GEO Coastlines`, `GEO Lakes`, `GEO Rivers`, `RWY`, `RWY Labels`, `MRVA`, `MRVA Labels`,
`MISC`, `MISC Labels`, `ILS`.

**List entries** are one of two forms:

- An ident, such as `"RULOS"`. The game uses the point of that type nearest the airport.
- An object, such as `{"ident": "TOTKI", "lat": 41.12, "lon": 1.89}`. The game uses the
  point nearest that position. Use this when two points near the airport share an ident.

## What this file changes in the game

- **CUR** (the default) draws the curated points at every zoom level. **ALL** draws every
  waypoint, with the usual zoom cutoff. The VOR and NDB rows follow the same switch when
  the file lists them.
- **No lists:** an airport with no file, or a file with no lists, curates the named points
  its own SIDs, STARs and approaches use. A file's lists replace that whole set. A type you
  leave out is then not curated.
- **Layers and ILS length** apply over a session skin's own display, for example the
  Spanish skin's. The player's saved display still wins.
- **Player choices:** right-clicking the map hides a drawn point or shows a nearby hidden
  one. The game keeps these choices per airport, and they win over the file.

## Common mistakes

- Leaving a list out to hide a type. Use an empty list; a missing list does not hide anything.
- Using the bare ident when two nearby points share it. Add `lat` and `lon`.
- Adding `airac_overrides`. This file has no [[AIRAC Variants]]; the validator rejects the key.
- Expecting the file to reset a layer you already changed at that airport.

## Reference

The repository holds the [file contract](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/map-display.md).

Return to [[Home]] or [[Test Locally]].
