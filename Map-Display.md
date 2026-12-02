# Customise radar map display defaults

Create `map_display.json` at the FIR, TMA, or airport scope to configure default MAPS layer toggles, extended localizer feather lengths, curated waypoint/navaid filters, and per-position overrides (`positions.<CALL_SIGN>`).

The maintainer contract lives in [map-display.md](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/map-display.md).

## Where it goes

Put `map_display.json` in a FIR/ARTCC, terminal, or airport folder.
Example: `L/LE/LECM/LECM_R2/MADRID_TMA/map_display.json` or `.../LEMD/map_display.json`. See [[Content Hierarchy]].
For local testing, place it at `community\map_display\local\<ICAO>.json` (or `community\map_display\<scope>\map_display.json`); see [[Test Locally]].

## The file

# `map_display.json` Field Reference

<!-- modding-schema-fields:start:map_display -->
<!-- Generated from config/modding_schemas/map_display.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | fir_or_tma_or_airport | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `notes` | string | No | fir_or_tma_or_airport | Optional maintainer notes describing this radar map display preset. |
| `layers` | map of boolean | No | fir_or_tma_or_airport | Default on/off toggle state keyed by MAPS layer name (e.g. FIX, VOR, ILS). |
| `ils_length_nm` | integer (1..50) | No | fir_or_tma_or_airport | Default extended localizer feather length in nautical miles (1-50). |
| `fixes` | list of string | No | fir_or_tma_or_airport | Default curated waypoint/fix idents drawn when curated map mode is active. |
| `vors` | list of string | No | fir_or_tma_or_airport | Default curated VOR navaid idents drawn when curated map mode is active. |
| `ndbs` | list of string | No | fir_or_tma_or_airport | Default curated NDB navaid idents drawn when curated map mode is active. |
| `positions` | map of object | No | fir_or_tma_or_airport | Per-position display overrides keyed by position call sign (e.g. ESOS 12679, LEBL_CORE_APP, LECM_R1_CTR or LEBLTWR). |
| `positions.<CALL_SIGN>.layers` | map of boolean | No | fir_or_tma_or_airport | MAPS layer toggles replacing defaults when working this position. |
| `positions.<CALL_SIGN>.ils_length_nm` | integer (1..50) | No | fir_or_tma_or_airport | Position-specific extended localizer feather length in NM (1-50). |
| `positions.<CALL_SIGN>.airspaces` | list of string | No | fir_or_tma_or_airport | Airspace layer names enabled for this position. |
| `positions.<CALL_SIGN>.fixes` | list of string | No | fir_or_tma_or_airport | Curated fix idents shown when working this position (replaces default fixes). |
| `positions.<CALL_SIGN>.vors` | list of string | No | fir_or_tma_or_airport | Curated VOR idents shown when working this position (replaces default vors). |
| `positions.<CALL_SIGN>.ndbs` | list of string | No | fir_or_tma_or_airport | Curated NDB idents shown when working this position (replaces default ndbs). |
<!-- modding-schema-fields:end:map_display -->

## Validate

From the community clone root:

```powershell
python tools/map_display_manifest.py --validate-only
```

Return to [[Home]] or [[Test Locally]].
