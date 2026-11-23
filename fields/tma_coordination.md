# `tma_coordination.json` Field Reference

<!-- modding-schema-fields:start:tma_coordination -->
<!-- Generated from config/modding_schemas/tma_coordination.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | Yes | tma | Modding file format version (must be 3). |
| `agreements` | list of object | Yes | tma | Letters of agreement and position hand-off rules sorted by derived specificity (position ends > runways > fix). |
| `agreements[].name` | string | Yes | tma | Unique agreement identifier within the file. |
| `agreements[].from` | string | Yes | tma | Transferring centre ID, unit ID, or position call sign. |
| `agreements[].to` | string | Yes | tma | Receiving centre ID, unit ID, or position call sign. |
| `agreements[].arrives` | list of string | No | tma | Arrival airport ICAO codes matched by this agreement. |
| `agreements[].departs` | list of string | No | tma | Departure airport ICAO codes matched by this agreement. |
| `agreements[].fix` | list of string | No | tma | Boundary fix names along the route where the agreed level applies. |
| `agreements[].level` | string | Yes | tma | Agreed transfer level: flight level (F###), altitude (A###), or parity (EVEN / ODD). |
| `agreements[].runways` | list of string | No | tma | Active runway ends (or presets) restricting when this row applies. |
<!-- modding-schema-fields:end:tma_coordination -->
