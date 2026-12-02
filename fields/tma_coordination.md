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
