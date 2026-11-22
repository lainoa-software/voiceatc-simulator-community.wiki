# Write an ACC coordination file

`acc_coordination.json` holds a FIR's own letters of agreement: the levels one centre hands traffic to another
centre at. It takes the rows of a TMA letter, between centre units instead of terminal ones.

The file is optional. No FIR file ships one yet; the game already loads and checks it when it is there, and the
session's agreed levels today come from the terminal bundle's [[TMA Coordination]] file.

Use the published letter of agreement. Where public sources disagree, use the network (VATSIM) value.

## Prerequisites

- Complete [[ACC Structure]]: every `from` and `to` names a centre unit it declares.
- Know the real letters between the FIR's sectors and its neighbours.

## Where it goes

Put `acc_coordination.json` in the **FIR/ARTCC folder**, beside `acc_structure.json`.
Example: `L/LE/LECB/acc_coordination.json`. See [[Content Hierarchy]].

## The file

<!-- modding-schema-fields:start:acc_coordination -->
<!-- Generated from config/modding_schemas/acc_coordination.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (2..2) | Yes | fir_acc | ACC coordination schema format version (must be 2). |
| `agreements` | list of object | Yes | fir_acc | Center-to-center letters of agreement owned by this FIR. |
| `agreements[].name` | string | Yes | fir_acc | Unique identifier for the en-route agreement row. |
| `agreements[].from` | string | Yes | fir_acc | Originating ACC unit ID transferring control. |
| `agreements[].to` | string | Yes | fir_acc | Receiving ACC or downstream unit ID. |
| `agreements[].departs` | list of string | No | fir_acc | Departure airport ICAO codes to which this letter applies. |
| `agreements[].arrives` | list of string | No | fir_acc | Arrival airport ICAO codes to which this letter applies. |
| `agreements[].fix` | list of string | No | fir_acc | FIR boundary fixes where the agreed handoff level applies. |
| `agreements[].climb` | string | No | fir_acc | Agreed climb altitude/flight level across the ACC boundary. |
| `agreements[].descent` | string | No | fir_acc | Agreed descent altitude/flight level across the ACC boundary. |
| `agreements[].priority` | integer (0..) | No | fir_acc | Precedence when multiple ACC agreement rows match a flow (higher wins). |
| `agreements[].runways` | list of string | No | fir_acc | Optional active runway filter. |
| `agreements[].release_kind` | string | Reserved | fir_acc | Reserved LoA release classification validated by TmaChecker. |
| `agreements[].holding` | string | Reserved | fir_acc | Reserved LoA holding point note validated by TmaChecker. |
| `agreements[].miles_in_trail` | number (0..) | Reserved | fir_acc | Reserved LoA in-trail spacing in NM validated by TmaChecker. |
| `agreements[].traffic_of_interest` | list of string | Reserved | fir_acc | Reserved LoA traffic-of-interest unit filter validated by TmaChecker. |
| `agreements[].go_around` | object | Reserved | fir_acc | Reserved LoA missed-approach specification validated by TmaChecker. |
| `agreements[].go_around.to` | string | Reserved | fir_acc | Reserved missed-approach receiving unit ID validated by TmaChecker. |
| `agreements[].go_around.climb` | string | Reserved | fir_acc | Reserved missed-approach climb level validated by TmaChecker. |
<!-- modding-schema-fields:end:acc_coordination -->

## The fields in plain words

### `schema`

Write `2`. A file that states another version is refused whole.

### `agreements[]`

One row per letter, with the shape a [[TMA Coordination]] row uses:

| Key | Meaning |
|---|---|
| `name` | A name unique in the file, such as `LECM_LECB_BORDER`. |
| `from`, `to` | The `id` of a centre unit handing the flow over and of the centre taking it, both from `acc_structure.json`. |
| `fix` | The boundary fix or fixes where the agreed level applies. |
| `arrives`, `departs` | The airports whose arrivals or departures the row covers. Give neither to cover every flow between the two centres. |
| `descent` or `climb` | The level, `F` or `A` and three digits: `F240` is FL240, `A090` is 9,000 ft. |
| `priority` | A whole number. The highest matching row wins; two rows for one flow, fix and priority are refused. |
| `runways` | Optional: the runway ends the row is for. |
| `release_kind`, `holding`, `miles_in_trail`, `traffic_of_interest`, `go_around` | Reserved: the checker accepts them, the game does not read them. Leave them out. |

The checker refuses an empty `fix` list and a row whose `from` or `to` names no centre unit.

## Example

No FIR file carries one yet. This is a real Madrid terminal letter, whose `from` is already a centre unit:

```json
{"name": "LEMD_ARR_ADUXO", "from": "LECM_CTR", "to": "LEMD_APP", "fix": ["ADUXO"],
 "arrives": ["LEMD"], "descent": "F210", "priority": 10}
```

A FIR file holds that same row shape with a centre at both ends: `from` and `to` each name an `id` of
`L/LE/LECM/acc_structure.json` or `L/LE/LECB/acc_structure.json`.

## Validate

From the community clone root:

```powershell
python tools/validate_all.py
```

## Common mistakes

- Naming a terminal approach unit here instead of a centre from [[ACC Structure]].
- Writing the level in feet instead of the letter's form.
- Adding a row for a flow a terminal letter already covers over the same fix.

Return to [[Home]] or [[Test Locally]].
