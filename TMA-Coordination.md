# Write a TMA coordination file

`tma_coordination.json` holds a terminal area's letters of agreement: the level one unit hands a flow to another
at. The game coordinates every arrival at the level the letter gives, and clears a departure to it.

The file is optional. A bundle without one works exactly as before.

Use the published letter of agreement. Where public sources disagree, use the network (VATSIM) value.

## Prerequisites

- Complete [[TMA Structure]]: every `from` and `to` names a unit it declares.
- Know the real letters for the flows of the airports the area serves.

## Where it goes

Put `tma_coordination.json` in the repository **terminal folder**, beside `tma_structure.json`.
Example: `K/KZBW/BOSTON_TMA/tma_coordination.json`. See [[Content Hierarchy]].

## The file

<!-- modding-schema-fields:start:tma_coordination -->
<!-- Generated from config/modding_schemas/tma_coordination.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (2..2) | Yes | tma | TMA coordination schema format version (must be 2). |
| `agreements` | list of object | Yes | tma | Letters of agreement defining handoff altitudes between TMA and neighbour units. |
| `agreements[].name` | string | Yes | tma | Unique identifier for the agreement row (also used by local agreement overrides). |
| `agreements[].from` | string | Yes | tma | Unit ID transferring control of the flight. |
| `agreements[].to` | string | Yes | tma | Unit ID receiving control of the flight. |
| `agreements[].departs` | list of string | No | tma | Departure airport ICAO codes to which this letter applies. |
| `agreements[].arrives` | list of string | No | tma | Arrival airport ICAO codes to which this letter applies. |
| `agreements[].fix` | list of string | No | tma | Boundary fix names along the route where the agreed level applies. |
| `agreements[].climb` | string | No | tma | Agreed climb altitude/flight level for departing traffic (e.g. F120 or A060). |
| `agreements[].descent` | string | No | tma | Agreed descent altitude/flight level for arriving traffic (e.g. F110 or A070). |
| `agreements[].priority` | integer (0..) | No | tma | Precedence when multiple agreement rows match a flow (higher wins). |
| `agreements[].runways` | list of string | No | tma | Optional active runway filter restricting when this agreement applies. |
| `agreements[].release_kind` | string | Reserved | tma | Reserved LoA release classification validated by TmaChecker. |
| `agreements[].holding` | string | Reserved | tma | Reserved LoA holding point note validated by TmaChecker. |
| `agreements[].miles_in_trail` | number (0..) | Reserved | tma | Reserved LoA in-trail spacing in NM validated by TmaChecker. |
| `agreements[].traffic_of_interest` | list of string | Reserved | tma | Reserved LoA traffic-of-interest unit filter validated by TmaChecker. |
| `agreements[].go_around` | object | Reserved | tma | Reserved LoA missed-approach handoff specification validated by TmaChecker. |
| `agreements[].go_around.to` | string | Reserved | tma | Reserved missed-approach receiving unit ID validated by TmaChecker. |
| `agreements[].go_around.climb` | string | Reserved | tma | Reserved missed-approach climb level validated by TmaChecker. |
<!-- modding-schema-fields:end:tma_coordination -->

## The fields in plain words

### `schema`

Write `2`. A file that states another version is refused whole.

### `agreements[]`

One row per letter. Each row:

| Key | Meaning |
|---|---|
| `name` | A name unique in the file, such as `KBOS_ARR_PROVI`. A player's own file changes a row by this name. |
| `from`, `to` | The `id` of the unit handing the flow over and of the unit taking it. For a departure from your position, `to` is the unit the flight is handed to. |
| `fix` | The fix the flow is handed over at, or a list of fixes (`["XOSTA", "BAVER"]`): the row then applies over any of them. An arrival row always names one. A departure row may leave it out: its level is then for every route leaving that airport, handed over where the flow leaves the `from` unit's air. |
| `arrives`, `departs` | The airports whose arrivals or departures the row covers, such as `["KBOS"]`. Give both to cover only flights from one of the `departs` airports to one of the `arrives` airports, like the departure and arrival fields of a EuroScope COPX line. |
| `descent` or `climb` | The level, `F` or `A` and three digits: `F090` is FL090, `A060` is 6,000 ft. `climb` is the highest level the departure is cleared to: a flight cruising lower is handed over at its cruise. |
| `priority` | A whole number. Where several rows match one flight the highest wins; two rows for one flow, fix and priority are refused. |
| `runways` | Optional: the runway ends the row is for (`["18L", "18R"]`). The row then applies only to a flow to or from one of them, so a runway configuration's own levels are rows at a higher priority. |
| `release_kind`, `holding`, `miles_in_trail`, `traffic_of_interest`, `go_around` | Reserved: the checker accepts them, the game does not read them. Leave them out. |

The arrival is handed over still descending to its row's level, and its first call says its present level and that
level. A flow no row covers is handed over at an estimate, drawn dashed with "~" in New Session's flows view; a
row's level is drawn solid ("Real").

## Example

Boston's first row. The centre hands each Boston arrival over its boundary fix to Boston Approach at 11,000 ft:

```json
{
  "schema": 2,
  "agreements": [
    {"name": "KBOS_ARR_PROVI", "from": "KZBW_CTR", "to": "KBOS_APP", "fix": ["PROVI"],
     "arrives": ["KBOS"], "descent": "A110", "priority": 10}
  ]
}
```

A departure row may name several fixes. Ibiza's departures are handed to Valencia Control over any of three fixes,
at most FL190, as the real letter states it:

```json
{"name": "LEIB_DEP_VALENCIA_NORTH", "from": "LEIB_APP", "to": "LECL_CTR",
 "fix": ["XOSTA", "BAVER", "INSUB"], "departs": ["LEIB"], "arrives": ["LEVC", "LECH"],
 "climb": "F190", "priority": 0}
```

## Your own agreed levels

A file of your own changes one bundle's rows without touching the shipped ones:
`user://community/agreements/local/{ICAO}.json`, `{"agreements": [...]}`, one file for each airport of the bundle.

- A row naming a shipped row patches only the keys it gives.
- A new name adds a complete row.
- A row that breaks a rule is refused alone, with one `[agreements]` log line, and the shipped level stays.

## Validate

From the community clone root:

```powershell
python tools/validate_all.py
```

It refuses an empty `fix` list, a row whose `from` or `to` names no unit, and a tie: two rows at one priority that
one flow could both match.

## Common mistakes

- Naming a unit the bundle's [[TMA Structure]] does not declare.
- Writing the level in feet (`11000`) instead of the letter's form (`A110`).
- Using `departs` and `arrives` for the wrong end of the flow.
- Giving two different flows the same level over one fix without saying which row wins.

Return to [[Home]] or [[Test Locally]].
