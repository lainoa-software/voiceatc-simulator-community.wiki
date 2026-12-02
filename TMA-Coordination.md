# Write a TMA coordination file

`tma_coordination.json` holds a terminal area's letters of agreement: the level one unit or position hands a flow to another at.

The file is optional. A bundle without one works as before.

## Prerequisites

- Complete [[TMA Definitions]] (`tma_definitions.json`) or the FIR's [[ACC Definitions]]: every `from` and `to` names a declared unit ID or position call sign.

## Where it goes

Put `tma_coordination.json` in the repository **terminal folder**, beside `tma_definitions.json` and `tma_layout.json`.
Example: `K/KZBW/BOSTON_TMA/tma_coordination.json`. See [[Content Hierarchy]].

## The file

# `tma_coordination.json` Field Reference

<!-- modding-schema-fields:start:tma_coordination -->
<!-- Generated from config/modding_schemas/tma_coordination.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | tma | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `agreements` | list of object | Yes | tma | Letters of agreement and position hand-off rules sorted by derived specificity (exact unit ends > position ends > runways > fix > traffic). |
| `agreements[].name` | string | Yes | tma | Unique agreement identifier within the file. |
| `agreements[].from` | string | Yes | tma | Transferring centre ID, unit ID, or position call sign. A position call sign matches the flights that position works in the active configuration. The NEIGHBOURS layer reads the end by the same test (TmaAgreements.names_end). |
| `agreements[].to` | string | Yes | tma | Receiving centre ID, unit ID, or position call sign. A position call sign matches the flights that position works in the active configuration. The NEIGHBOURS layer reads the end by the same test (TmaAgreements.names_end). |
| `agreements[].arrives` | list of string | No | tma | Arrival airport ICAO codes matched by this agreement. |
| `agreements[].departs` | list of string | No | tma | Departure airport ICAO codes matched by this agreement. |
| `agreements[].fix` | list of string | No | tma | Boundary fix names along the route where the agreed level applies. One level per fix covers every airport of one from, to and direction. |
| `agreements[].level` | string | Yes | tma | Agreed transfer level: flight level (F###), altitude (A###), or parity (EVEN / ODD). |
| `agreements[].runways` | list of string | No | tma | Active runway ends (or presets) restricting when this row applies. |
<!-- modding-schema-fields:end:tma_coordination -->

## The fields in plain words

- `agreements[]`: sorted automatically by derived specificity (`from`/`to` position call signs beat unit IDs, `runways` filters beat un-scoped, and explicit `fix` matches beat airport-wide defaults).
- `level`: agreed handoff altitude or flight level (`F###`, `A###`, `EVEN`, or `ODD`).

## Example

```json
{
  "agreements": [
    {
      "name": "KBOS_ARR_PROVI",
      "from": "KZBW_CTR",
      "to": "KBOS_APP",
      "fix": ["PROVI"],
      "arrives": ["KBOS"],
      "level": "A110"
    }
  ]
}
```

## Your own agreed levels

A local override file at `user://community/agreements/local/{ICAO}.json` (`{"agreements": [...]}`) overrides matching `name` rows without touching the shipped bundle.

## Validate

From the community clone root:

```powershell
python tools/validate_all.py
```

Return to [[Home]] or [[Test Locally]].
