# `acc_coordination.json` Field Reference

<!-- modding-schema-fields:start:acc_coordination -->
<!-- Generated from config/modding_schemas/acc_coordination.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | Yes | fir_acc | Modding file format version (must be 3). |
| `agreements` | list of object | Yes | fir_acc | Letters of agreement and position hand-off rules sorted by derived specificity (position ends > runways > fix). |
| `agreements[].name` | string | Yes | fir_acc | Unique agreement identifier within the file. |
| `agreements[].from` | string | Yes | fir_acc | Transferring centre ID, unit ID, or position call sign. |
| `agreements[].to` | string | Yes | fir_acc | Receiving centre ID, unit ID, or position call sign. |
| `agreements[].arrives` | list of string | No | fir_acc | Arrival airport ICAO codes matched by this agreement. |
| `agreements[].departs` | list of string | No | fir_acc | Departure airport ICAO codes matched by this agreement. |
| `agreements[].fix` | list of string | No | fir_acc | Boundary fix names along the route where the agreed level applies. |
| `agreements[].level` | string | Yes | fir_acc | Agreed transfer level: flight level (F###), altitude (A###), or parity (EVEN / ODD). |
| `agreements[].runways` | list of string | No | fir_acc | Active runway ends (or presets) restricting when this row applies. |
<!-- modding-schema-fields:end:acc_coordination -->
