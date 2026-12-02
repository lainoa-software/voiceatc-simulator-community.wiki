# Patch procedure crossing constraints

Create `constraints.json` in an [[Airport]] folder to supply or correct published chart altitude and speed restrictions at procedure fixes.

## Where it goes

Put `constraints.json` in the repository **airport folder**, after the terminal scope.
Example: `E/ED/EDGG/FRANKFURT_MAIN_TMA/EDDF/constraints.json`. See [[Content Hierarchy]].
For local testing, place it at `community\constraints\local\<ICAO>.json`; see [[Test Locally]].

## The file

<!-- modding-schema-fields:start:constraints -->
<!-- Generated from config/modding_schemas/constraints.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | airport | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `airport` | string | Yes | airport | ICAO code of the airport these crossing constraints patch. |
| `airac_min` | integer (1..) | No | airport | Minimum AIRAC cycle (YYCC) for which this file was authored. |
| `stars` | map of object | No | airport | STAR procedure or STAR.TRANSITION map of waypoint crossing constraints. |
| `sids` | map of object | No | airport | SID procedure or SID.TRANSITION map of waypoint crossing constraints. |
| `approaches` | map of object | No | airport | Instrument approach or APPROACH.TRANSITION map of waypoint crossing constraints. |
| `<BUCKET>.<PROC>.<FIX>` | object | No | airport | Chart crossing restrictions at one procedure waypoint. |
| `<BUCKET>.<PROC>.<FIX>.altitude` | object | No | airport | Altitude restriction using published chart wording (at_ft excludes bounds; at_or_above_ft and at_or_below_ft together form a window). |
| `<BUCKET>.<PROC>.<FIX>.altitude.at_ft` | integer (0..) | No | airport | Mandatory crossing altitude in feet (excludes at_or_above_ft and at_or_below_ft). |
| `<BUCKET>.<PROC>.<FIX>.altitude.at_or_above_ft` | integer (0..) | No | airport | Minimum crossing altitude floor in feet. |
| `<BUCKET>.<PROC>.<FIX>.altitude.at_or_below_ft` | integer (0..) | No | airport | Maximum crossing altitude ceiling in feet. |
| `<BUCKET>.<PROC>.<FIX>.speed` | object | No | airport | Speed restriction using published chart wording. |
| `<BUCKET>.<PROC>.<FIX>.speed.at_kt` | integer (1..) | No | airport | Exact indicated airspeed restriction in knots. |
| `<BUCKET>.<PROC>.<FIX>.speed.at_or_above_kt` | integer (1..) | No | airport | Minimum indicated airspeed restriction in knots. |
| `<BUCKET>.<PROC>.<FIX>.speed.at_or_below_kt` | integer (1..) | No | airport | Maximum indicated airspeed restriction in knots. |
<!-- modding-schema-fields:end:constraints -->

## Validate

From the community clone root:

```powershell
python tools/constraints_manifest.py --validate-only
```

Return to [[Home]] or [[Test Locally]].
