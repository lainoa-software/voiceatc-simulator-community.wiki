# Define departure climb variants

Create `departure_variants.json` in an [[Airport]] folder to author published alternate SID climb geometries (for example chart-specific aircraft-type, route-fix, or UTC-window initial climb paths) keyed by SID ident.

For spawn eligibility see [[Procedure Use]] (`procedure_use.json`), and for initial cleared altitudes see [[Initial Climb]] (`initial_climb.json`).

## Where it goes

Put `departure_variants.json` in the repository **airport folder**, after the terminal scope.
Example: `E/ED/EDGG/FRANKFURT_MAIN_TMA/EDDF/departure_variants.json`. See [[Content Hierarchy]].
For local testing, place it in `community\procedure_options\<scope>\<ICAO>\departure_variants.json`; see [[Test Locally]].

## The file

<!-- modding-schema-fields:start:departure_variants -->
<!-- Generated from config/modding_schemas/departure_variants.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | airport | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `airport` | string | Yes | airport | ICAO code of the airport these departure climb variants belong to. |
| `airac_min` | integer (1..) | No | airport | Minimum AIRAC cycle (YYCC) for which this file was authored. |
| `sids` | map of object | Yes | airport | Curated alternate SID climb variants keyed by SID ident. |
| `sids.<IDENT>.variants` | list of object | Yes | airport | Ordered climb variants evaluated for this SID. |
| `sids.<IDENT>.variants[].id` | string | Yes | airport | Short identifier for this climb variant. |
| `sids.<IDENT>.variants[].display_name` | string | No | airport | Display title of the climb variant. |
| `sids.<IDENT>.variants[].runways` | list of string | No | airport | Runway ends to which this climb variant applies. |
| `sids.<IDENT>.variants[].auto_rule` | object | Yes | airport | Condition selecting this climb variant for a departure flight. |
| `sids.<IDENT>.variants[].auto_rule.kind` | enum (`route_contains`, `aircraft_type`, `utc_window`, `fallback`) | Yes | airport | Matcher type used to evaluate the climb variant rule. |
| `sids.<IDENT>.variants[].auto_rule.values` | list of string | No | airport | Route tokens or aircraft types matched by route_contains/aircraft_type. |
| `sids.<IDENT>.variants[].auto_rule.start_minute` | integer (0..1440) | No | airport | UTC window start minute of day (0-1439) for utc_window auto_rule. |
| `sids.<IDENT>.variants[].auto_rule.end_minute` | integer (0..1440) | No | airport | UTC window end minute of day (0-1440) for utc_window auto_rule. |
| `sids.<IDENT>.variants[].legs` | list of object | Yes | airport | Ordered leg sequence defining the climb variant path. |
| `sids.<IDENT>.variants[].legs[].type` | enum (`track_to_fix`, `course_to_fix`, `direct_to_fix`, `dme_arc`, `constant_radius_arc`, `course_to_altitude`, `heading_to_altitude`, `from_fix_manual`, `heading_to_manual`, `hold_manual`, `hold_single`, `course_to_dme`, `course_to_intercept`, `course_to_radial`, `fix_to_altitude`, `track_to_distance`, `fix_to_dme`, `heading_to_dme`, `heading_to_intercept`, `heading_to_radial`) | No | airport | Readable leg path terminator type (defaults to track_to_fix). |
| `sids.<IDENT>.variants[].legs[].ident` | string | No | airport | Terminating waypoint or navaid ident for this leg. |
| `sids.<IDENT>.variants[].legs[].course` | number (0..360) | No | airport | Magnetic course or heading in degrees. |
| `sids.<IDENT>.variants[].legs[].turn_direction` | string | No | airport | Turn direction code (L or R). |
| `sids.<IDENT>.variants[].legs[].altitude` | object | No | airport | Altitude restriction using published chart wording (at_ft excludes bounds; at_or_above_ft and at_or_below_ft together form a window). |
| `sids.<IDENT>.variants[].legs[].altitude.at_ft` | integer (0..) | No | airport | Mandatory crossing altitude in feet (excludes at_or_above_ft and at_or_below_ft). |
| `sids.<IDENT>.variants[].legs[].altitude.at_or_above_ft` | integer (0..) | No | airport | Minimum crossing altitude floor in feet. |
| `sids.<IDENT>.variants[].legs[].altitude.at_or_below_ft` | integer (0..) | No | airport | Maximum crossing altitude ceiling in feet. |
| `sids.<IDENT>.variants[].legs[].speed` | object | No | airport | Speed restriction using published chart wording. |
| `sids.<IDENT>.variants[].legs[].speed.at_kt` | integer (1..) | No | airport | Exact indicated airspeed restriction in knots. |
| `sids.<IDENT>.variants[].legs[].speed.at_or_above_kt` | integer (1..) | No | airport | Minimum indicated airspeed restriction in knots. |
| `sids.<IDENT>.variants[].legs[].speed.at_or_below_kt` | integer (1..) | No | airport | Maximum indicated airspeed restriction in knots. |
| `sids.<IDENT>.variants[].legs[].recommended_navaid` | string | No | airport | Reference VOR/DME navaid ident for the leg. |
| `sids.<IDENT>.variants[].legs[].distance_nm` | number (0..) | No | airport | Leg or DME distance in nautical miles. |
| `sids.<IDENT>.variants[].legs[].endpoint` | object | No | airport | Radial/DME point definition when the leg terminates at a synthetic point. |
| `sids.<IDENT>.variants[].legs[].endpoint.kind` | enum (`radial_dme`) | Yes | airport | Endpoint construction rule (radial_dme). |
| `sids.<IDENT>.variants[].legs[].endpoint.navaid` | string | Yes | airport | Reference navaid ident for radial/DME placement. |
| `sids.<IDENT>.variants[].legs[].endpoint.radial` | number (0..360) | Yes | airport | Magnetic radial from navaid in degrees. |
| `sids.<IDENT>.variants[].legs[].endpoint.distance_nm` | number (0..) | Yes | airport | DME distance from navaid in nautical miles. |
| `sids.<IDENT>.variants[].legs[].crossing` | object | No | airport | Synthetic crossing point computed before terminating this leg. |
| `sids.<IDENT>.variants[].legs[].crossing.id` | string | No | airport | Suffix identifier for the synthesized crossing waypoint. |
| `sids.<IDENT>.variants[].legs[].crossing.altitude` | object | No | airport | Altitude restriction using published chart wording (at_ft excludes bounds; at_or_above_ft and at_or_below_ft together form a window). |
| `sids.<IDENT>.variants[].legs[].crossing.altitude.at_ft` | integer (0..) | No | airport | Mandatory crossing altitude in feet (excludes at_or_above_ft and at_or_below_ft). |
| `sids.<IDENT>.variants[].legs[].crossing.altitude.at_or_above_ft` | integer (0..) | No | airport | Minimum crossing altitude floor in feet. |
| `sids.<IDENT>.variants[].legs[].crossing.altitude.at_or_below_ft` | integer (0..) | No | airport | Maximum crossing altitude ceiling in feet. |
| `sids.<IDENT>.variants[].legs[].crossing.first_of` | list of object | Yes | airport | Candidate intercept geometries; the closest valid intersection along track wins. |
| `sids.<IDENT>.variants[].legs[].crossing.first_of[].kind` | enum (`dme`, `radial`) | Yes | airport | Intercept geometry kind (dme arc or radial). |
| `sids.<IDENT>.variants[].legs[].crossing.first_of[].navaid` | string | Yes | airport | Navaid ident for the intercept check. |
| `sids.<IDENT>.variants[].legs[].crossing.first_of[].distance_nm` | number (0..) | No | airport | DME distance in NM when kind is dme. |
| `sids.<IDENT>.variants[].legs[].crossing.first_of[].radial` | number (0..360) | No | airport | Magnetic radial in degrees when kind is radial. |
| `sids.<IDENT>.variants[].legs[].containment` | list of object | No | airport | Optional chart-containment assertions kept for tooling validation (ignored by the game). |
| `sids.<IDENT>.variants[].legs[].containment[].kind` | enum (`east_of_radial`, `max_dme`) | Yes | airport | Containment assertion rule kind (east_of_radial or max_dme). |
| `sids.<IDENT>.variants[].legs[].containment[].navaid` | string | Yes | airport | Reference navaid ident for the containment assertion. |
| `sids.<IDENT>.variants[].legs[].containment[].radial` | number (0..360) | No | airport | Boundary radial in degrees when kind is east_of_radial. |
| `sids.<IDENT>.variants[].legs[].containment[].distance_nm` | number (0..) | No | airport | Maximum DME distance in nautical miles when kind is max_dme. |
<!-- modding-schema-fields:end:departure_variants -->

## Leg restrictions and points

Every leg uses readable `type` names (such as `track_to_fix`, `course_to_altitude`, `heading_to_radial`), published `altitude` wording (`at_ft`, `at_or_above_ft`, `at_or_below_ft`), `speed` wording (`at_kt`, `at_or_above_kt`, `at_or_below_kt`), and optional synthetic `endpoint` or `crossing` intercepts.

## Validate

From the community clone root:

```powershell
python tools/procedure_options_manifest.py --validate-only
```

Return to [[Home]] or [[Test Locally]].
