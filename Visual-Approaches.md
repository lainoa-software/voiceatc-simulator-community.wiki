# Add charted visual approaches

Create `visual_approaches.json` in an [[Airport]] folder to define published charted visual approach procedures together with their sight references and optional go-around procedures in one unified file.

Always cite the authoritative AIP/FAA chart publication in `source` and verify sight-reference geometry carefully; see the [visual procedures contract](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/visual-procedures.md) and the [launch portfolio](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/visual-procedures-launch-portfolio.md).

## Where it goes

Put `visual_approaches.json` in the repository **airport folder**, after the terminal scope.
Example: `K/KZBW/BOSTON_TMA/KBOS/visual_approaches.json`. See [[Content Hierarchy]].
For local testing, copy it to `community\visual_procedures\overrides\<ICAO>.json` (or hierarchy path under `community\visual_procedures\`); see [[Test Locally#visual-procedures-and-their-companion-files]].

## The file

<!-- modding-schema-fields:start:visual_approaches -->
<!-- Generated from config/modding_schemas/visual_approaches.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | airport | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `airport` | string | Yes | airport | Four-letter ICAO code of the destination airport. |
| `airac_min` | integer (1..) | No | airport | Minimum AIRAC cycle (YYCC) for which this file was authored. |
| `procedures` | list of object | Yes | airport | Published charted visual approach procedures at this airport. |
| `procedures[].id` | string | Yes | airport | Stable uppercase identifier for this visual approach procedure. |
| `procedures[].name` | string | Yes | airport | Display name of the charted visual approach. |
| `procedures[].aliases` | list of string | No | airport | Recognized spoken aliases for phraseology and voice resolution. |
| `procedures[].classification` | enum (`charted_ifr_visual`) | Yes | airport | Procedure classification (charted_ifr_visual). |
| `procedures[].policy_profile` | enum (`FAA`, `ICAO`) | Yes | airport | Regulatory clearance phraseology profile (FAA or ICAO). |
| `procedures[].source` | object | Yes | airport | Published chart source provenance. |
| `procedures[].source.authority` | string | Yes | airport | Publishing aviation authority. |
| `procedures[].source.chart_title` | string | Yes | airport | Published chart title. |
| `procedures[].source.url` | string | Yes | airport | HTTPS URL for the published chart. |
| `procedures[].source.effective_date` | string | No | airport | Chart effective date (YYYY-MM-DD). |
| `procedures[].source.airac` | string | No | airport | Four-digit AIRAC cycle code. |
| `procedures[].source.checked_date` | string | Yes | airport | Date the source was verified (YYYY-MM-DD). |
| `procedures[].availability` | object | No | airport | Weather and operational availability constraints. |
| `procedures[].availability.ceiling_ft` | integer (0..) | No | airport | Minimum required cloud ceiling in feet. |
| `procedures[].availability.visibility` | object | No | airport | Minimum required visibility threshold. |
| `procedures[].availability.visibility.value` | number (0..) | Yes | airport | Minimum visibility value. |
| `procedures[].availability.visibility.unit` | string | Yes | airport | Visibility unit (sm, m, or km). |
| `procedures[].availability.daylight_required` | boolean | No | airport | True if approach is restricted to daylight hours. |
| `procedures[].availability.tower_required` | boolean | No | airport | True if an operational tower is required. |
| `procedures[].availability.notes` | string | No | airport | Additional chart notes. |
| `procedures[].variants` | list of object | Yes | airport | Runway or entry variants for this charted visual approach. |
| `procedures[].variants[].id` | string | Yes | airport | Unique identifier for this visual approach variant. |
| `procedures[].variants[].runway` | string | Yes | airport | Landing runway designator served by this variant. |
| `procedures[].variants[].clearance_name` | string | Yes | airport | Spoken clearance name used by ATC and pilots. |
| `procedures[].variants[].entry_point_id` | string | Yes | airport | Leg ID of the entry point (must match the first leg). |
| `procedures[].variants[].sight_reference_point_id` | string | Yes | airport | Leg ID of the charted visual sight reference point. |
| `procedures[].variants[].join_policy` | enum (`entry_required`, `forward_route`) | No | airport | Whether traffic must join at entry_point_id or along any forward route leg. |
| `procedures[].variants[].sight_reference` | object | No | airport | Legacy inline sight reference phraseology metadata when sight_references is omitted. |
| `procedures[].variants[].sight_reference.name` | string | Yes | airport | Display name of the sight reference. |
| `procedures[].variants[].sight_reference.aliases` | list of string | No | airport | Spoken aliases for the sight reference. |
| `procedures[].variants[].sight_reference.scope` | enum (`point`, `route`) | Yes | airport | Whether pilot reports a point or follows a visual route. |
| `procedures[].variants[].sight_references` | object | No | airport | Merged sight-reference definitions and default report phraseology for this variant. |
| `procedures[].variants[].sight_references.default_reference_id` | string | Yes | airport | Default sight reference ID from references[]. |
| `procedures[].variants[].sight_references.references` | list of object | Yes | airport | List of charted sight references valid for this variant. |
| `procedures[].variants[].sight_references.references[].id` | string | Yes | airport | Stable uppercase identifier for this sight reference. |
| `procedures[].variants[].sight_references.references[].name` | string | Yes | airport | Primary phraseology name reported in sight. |
| `procedures[].variants[].sight_references.references[].aliases` | list of string | No | airport | Spoken phraseology aliases accepted for pilot report. |
| `procedures[].variants[].sight_references.references[].source` | object | Yes | airport | Source citation for this sight reference. |
| `procedures[].variants[].sight_references.references[].source.authority` | string | Yes | airport | Publishing aviation authority. |
| `procedures[].variants[].sight_references.references[].source.chart_title` | string | Yes | airport | Published chart title. |
| `procedures[].variants[].sight_references.references[].source.url` | string | Yes | airport | HTTPS chart URL. |
| `procedures[].variants[].sight_references.references[].source.effective_date` | string | No | airport | Chart effective date (YYYY-MM-DD). |
| `procedures[].variants[].sight_references.references[].source.airac` | string | No | airport | Four-digit AIRAC cycle code. |
| `procedures[].variants[].sight_references.references[].source.checked_date` | string | Yes | airport | Date the source was checked (YYYY-MM-DD). |
| `procedures[].variants[].sight_references.references[].geometry` | object | Yes | airport | Geometry binding this sight reference to a point, route of legs, or airport. |
| `procedures[].variants[].sight_references.references[].geometry.kind` | enum (`point`, `route`, `airport`) | Yes | airport | Sight reference geometry type. |
| `procedures[].variants[].sight_references.references[].geometry.leg_id` | string | No | airport | Visual approach leg ID anchoring a point sight reference. |
| `procedures[].variants[].sight_references.references[].geometry.leg_ids` | list of string | No | airport | Ordered visual approach leg IDs forming a route sight reference. |
| `procedures[].variants[].sight_references.references[].geometry.point` | point | No | airport | [lat, lon] coordinate pair for a standalone point sight reference. |
| `procedures[].variants[].legs` | list of object | Yes | airport | Ordered visual approach legs leading to final. |
| `procedures[].variants[].legs[].id` | string | Yes | airport | Unique leg identifier within this variant. |
| `procedures[].variants[].legs[].name` | string | Yes | airport | Human-readable chart fix or landmark name. |
| `procedures[].variants[].legs[].type` | enum (`track_to_fix`, `course_to_fix`, `dme_arc`, `constant_radius_arc`) | Yes | airport | Readable leg path terminator type (track_to_fix, course_to_fix, dme_arc, constant_radius_arc). |
| `procedures[].variants[].legs[].point` | point | Yes | airport | [lat, lon] decimal coordinate pair for the leg terminating point. |
| `procedures[].variants[].legs[].fly_over` | boolean | Yes | airport | True when the point must be overflown rather than passed fly-by. |
| `procedures[].variants[].legs[].course_deg` | number (0..360) | No | airport | Inbound magnetic course in degrees for course_to_fix legs. |
| `procedures[].variants[].legs[].reference` | string | No | airport | Chart ground track/landmark description for course_to_fix legs. |
| `procedures[].variants[].legs[].arc_center` | point | No | airport | [lat, lon] arc center coordinate pair for dme_arc / constant_radius_arc legs. |
| `procedures[].variants[].legs[].arc_radius_nm` | number (0..) | No | airport | Arc radius in nautical miles. |
| `procedures[].variants[].legs[].turn_direction` | enum (`L`, `R`) | No | airport | Turn direction along arc legs (L or R). |
| `procedures[].variants[].legs[].altitude` | object | No | airport | Altitude restriction using published chart wording (at_ft excludes bounds; at_or_above_ft and at_or_below_ft together form a window). |
| `procedures[].variants[].legs[].altitude.at_ft` | integer (0..) | No | airport | Mandatory crossing altitude in feet (excludes at_or_above_ft and at_or_below_ft). |
| `procedures[].variants[].legs[].altitude.at_or_above_ft` | integer (0..) | No | airport | Minimum crossing altitude floor in feet. |
| `procedures[].variants[].legs[].altitude.at_or_below_ft` | integer (0..) | No | airport | Maximum crossing altitude ceiling in feet. |
| `procedures[].variants[].legs[].altitude.recommended` | boolean | No | airport | True when the published chart shows this altitude as recommended rather than mandatory. |
| `procedures[].variants[].legs[].speed` | object | No | airport | Speed restriction using published chart wording. |
| `procedures[].variants[].legs[].speed.at_kt` | integer (1..) | No | airport | Exact indicated airspeed restriction in knots. |
| `procedures[].variants[].legs[].speed.at_or_above_kt` | integer (1..) | No | airport | Minimum indicated airspeed restriction in knots. |
| `procedures[].variants[].legs[].speed.at_or_below_kt` | integer (1..) | No | airport | Maximum indicated airspeed restriction in knots. |
| `procedures[].variants[].legs[].speed.recommended` | boolean | No | airport | True when the published chart shows this speed as recommended rather than mandatory. |
| `procedures[].variants[].final` | object | No | airport | Published visual final segment course and glidepath. |
| `procedures[].variants[].final.course_deg` | number (0..360) | No | airport | Final visual approach course in degrees. |
| `procedures[].variants[].final.glidepath_deg` | number (1..10) | No | airport | Visual glidepath angle in degrees. |
| `procedures[].variants[].go_around` | object | No | airport | Charted missed approach / go-around procedure attached directly to this visual approach variant. |
| `procedures[].variants[].go_around.terminal_policy` | enum (`HOLD_INDEFINITE`, `HOLD_ONCE`, `HOLD_AT_LAST_FIX`, `REQUEST_INSTRUCTIONS`) | Yes | airport | Action taken after completing the final missed approach leg. |
| `procedures[].variants[].go_around.source` | object | Yes | airport | Chart source provenance for this go-around procedure. |
| `procedures[].variants[].go_around.source.authority` | string | Yes | airport | Publishing aviation authority. |
| `procedures[].variants[].go_around.source.chart_title` | string | Yes | airport | Published chart title. |
| `procedures[].variants[].go_around.source.url` | string | Yes | airport | HTTPS chart URL. |
| `procedures[].variants[].go_around.source.effective_date` | string | No | airport | Chart effective date (YYYY-MM-DD). |
| `procedures[].variants[].go_around.source.airac` | string | No | airport | Four-digit AIRAC cycle code. |
| `procedures[].variants[].go_around.source.checked_date` | string | Yes | airport | Date the go-around source was checked (YYYY-MM-DD). |
| `procedures[].variants[].go_around.legs` | list of object | Yes | airport | Ordered go-around leg sequence using readable leg names and [lat, lon] points. |
| `procedures[].variants[].go_around.legs[].sequence` | integer (1..) | Yes | airport | Strictly increasing integer step number. |
| `procedures[].variants[].go_around.legs[].type` | enum (`track_to_fix`, `course_to_fix`, `direct_to_fix`, `dme_arc`, `constant_radius_arc`, `course_to_altitude`, `heading_to_altitude`, `from_fix_manual`, `heading_to_manual`, `hold_manual`, `hold_single`, `course_to_dme`, `course_to_intercept`, `course_to_radial`, `fix_to_altitude`, `track_to_distance`, `fix_to_dme`, `heading_to_dme`, `heading_to_intercept`, `heading_to_radial`) | Yes | airport | Readable leg path terminator type (course_to_altitude, direct_to_fix, hold_manual, etc.). |
| `procedures[].variants[].go_around.legs[].ident` | string | No | airport | Terminating waypoint or holding fix ident. |
| `procedures[].variants[].go_around.legs[].point` | point | No | airport | [lat, lon] decimal coordinate pair for fix-terminated go-around legs. |
| `procedures[].variants[].go_around.legs[].course` | number (0..360) | No | airport | Magnetic course or heading in degrees. |
| `procedures[].variants[].go_around.legs[].turn_direction` | enum (`L`, `R`) | No | airport | Turn direction code (L or R). |
| `procedures[].variants[].go_around.legs[].altitude` | object | No | airport | Altitude restriction using published chart wording (at_ft excludes bounds; at_or_above_ft and at_or_below_ft together form a window). |
| `procedures[].variants[].go_around.legs[].altitude.at_ft` | integer (0..) | No | airport | Mandatory crossing altitude in feet (excludes at_or_above_ft and at_or_below_ft). |
| `procedures[].variants[].go_around.legs[].altitude.at_or_above_ft` | integer (0..) | No | airport | Minimum crossing altitude floor in feet. |
| `procedures[].variants[].go_around.legs[].altitude.at_or_below_ft` | integer (0..) | No | airport | Maximum crossing altitude ceiling in feet. |
| `procedures[].variants[].go_around.legs[].speed` | object | No | airport | Speed restriction using published chart wording. |
| `procedures[].variants[].go_around.legs[].speed.at_kt` | integer (1..) | No | airport | Exact indicated airspeed restriction in knots. |
| `procedures[].variants[].go_around.legs[].speed.at_or_above_kt` | integer (1..) | No | airport | Minimum indicated airspeed restriction in knots. |
| `procedures[].variants[].go_around.legs[].speed.at_or_below_kt` | integer (1..) | No | airport | Maximum indicated airspeed restriction in knots. |
| `procedures[].variants[].go_around.legs[].distance` | number (0..) | No | airport | DME or leg distance in nautical miles. |
| `procedures[].variants[].go_around.legs[].description` | string | No | airport | Chart text instruction for manual/vector go-around legs. |
| `procedures[].variants[].go_around.legs[].recommended_navaid` | string | No | airport | Reference VOR/DME navaid ident. |
| `procedures[].variants[].go_around.legs[].recommended_navaid_point` | point | No | airport | [lat, lon] coordinate pair for the recommended navaid. |
| `procedures[].variants[].go_around.legs[].theta` | number (0..360) | No | airport | Magnetic bearing (theta) from recommended navaid. |
| `procedures[].variants[].go_around.legs[].rho` | number (0..) | No | airport | Distance (rho) in nautical miles from recommended navaid. |
| `procedures[].variants[].go_around.legs[].arc_center_ident` | string | No | airport | Identifier of the RF/AF arc center fix. |
| `procedures[].variants[].go_around.legs[].arc_center_point` | point | No | airport | [lat, lon] coordinate pair of the RF/AF arc center. |
<!-- modding-schema-fields:end:visual_approaches -->

## Validate

From the community clone root:

```powershell
python tools/visual_procedures_manifest.py --validate-only
```

Return to [[Home]] or [[Test Locally]].
