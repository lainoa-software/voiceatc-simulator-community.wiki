# Choose which procedures traffic uses

Create `procedure_use.json` in an [[Airport]] folder to control which SIDs, STARs, approaches, and approach transitions may be assigned to spawned traffic, set entry fixes (`join_from`), and apply aircraft type or wake filters.

Initial climb altitudes live separately in [[Initial Climb]] (`initial_climb.json`), and custom alternate SID paths live in [[Departure Variants]] (`departure_variants.json`).

## Prerequisites

- Define the airport's [[Runway Configs]].
- Confirm procedure identifiers in the game's navigation data.

## Keys without the cycle digit

A `sids` or `stars` entry may omit the AIRAC cycle digit using `<FIX>.<LETTER>` (for example `MARUN.E`). Put documents using cycleless keys under `airac_overrides` (`bundled` / `latest`, see [[AIRAC Variants]]), keeping exact names in the shared default.

## Where it goes

Put `procedure_use.json` in the repository **airport folder**, after the terminal scope.
Example: `L/LE/LECM/LECM_R2/MADRID_TMA/LEMD/procedure_use.json`.
For local hierarchy testing, copy it to `community\procedure_options\<scope>\<ICAO>\procedure_use.json` (or drop-in `community\procedure_options\local\<ICAO>.json`); see [[Test Locally]].

## The file

<!-- modding-schema-fields:start:procedure_use -->
<!-- Generated from config/modding_schemas/procedure_use.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | airport | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `airport` | string | Yes | airport | ICAO code of the airport these procedure use rules govern. |
| `airac_min` | integer (1..) | No | airport | Minimum AIRAC cycle (YYCC) for which this file was authored. |
| `use` | list of object | Yes | airport | Ordered procedure eligibility and spawn rules resolved by most-specific-wins (named procedure > kind, configs, runways). |
| `use[].kind` | enum (`all`, `sids`, `stars`, `approaches`, `transitions`) | No | airport | Blanket procedure bucket scope when no specific procedure IDs are named (e.g. transitions default). |
| `use[].sids` | list of string | No | airport | SID idents matched by this rule. |
| `use[].stars` | list of string | No | airport | STAR idents or STAR.TRANSITION keys matched by this rule. |
| `use[].approaches` | list of string | No | airport | Instrument approach idents matched by this rule. |
| `use[].transitions` | list of string | No | airport | Approach feeder transition idents matched by this rule. |
| `use[].configs` | list of string | No | airport | Runway configuration preset IDs for which this rule applies. |
| `use[].runways` | list of string | No | airport | Runway end designators for which this rule applies. |
| `use[].spawn` | boolean | No | airport | Whether automatic traffic spawning is enabled (true) or disabled (false). |
| `use[].join_from` | list of string | No | airport | Filed entry fixes from which arrivals may join matched STARs. |
| `use[].aircraft` | object | No | airport | Aircraft type and wake-category allow/deny filters. |
| `use[].aircraft.only` | object | No | airport | Restricts matched procedures exclusively to matching types or wake categories. |
| `use[].aircraft.only.types` | list of string | No | airport | Allowed ICAO aircraft type codes. |
| `use[].aircraft.only.wake` | list of enum (`L`, `M`, `H`, `J`) | No | airport | Allowed ICAO wake turbulence categories (L, M, H, J). |
| `use[].aircraft.except` | object | No | airport | Excludes matching aircraft types or wake categories from matched procedures. |
| `use[].aircraft.except.types` | list of string | No | airport | Excluded ICAO aircraft type codes. |
| `use[].aircraft.except.wake` | list of enum (`L`, `M`, `H`, `J`) | No | airport | Excluded ICAO wake turbulence categories (L, M, H, J). |
<!-- modding-schema-fields:end:procedure_use -->

## Specificity rules

Every entry in `use` matches by named procedure (`sids`, `stars`, `approaches`, `transitions`) or blanket `kind`, optionally narrowed by `configs` and `runways`. When more than one rule matches a procedure:

- Naming specific procedure IDs wins over a blanket `kind`.
- Matching a `configs` preset wins over a `runways` end filter, which wins over an unscoped airport rule.
- `aircraft.only` (`types` / `wake`) restricts eligibility strictly to matching flights; `aircraft.except` (`types` / `wake`) blocks matching flights.

## Validate

From the community clone root:

```powershell
python tools/procedure_options_manifest.py --validate-only
```

See also [[Initial Climb]], [[Departure Variants]], and [[Test Locally]].
