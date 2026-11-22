# Choose procedures for each flow

Create `procedure_options.json` in an [[Airport]] folder to control which SIDs,
STARs, and approaches may be assigned to spawned traffic, and to set the initial
climb altitude a departure is cleared to.

Use published operational information when available. Observed traffic can help,
but it does not prove that a procedure is generally valid.

## Prerequisites

- Define the airport's [[Runway Configs]].
- Know the applicable AIRAC cycle.
- Confirm procedure identifiers in the game's navigation data.

Procedure keys use abbreviated identifiers. For example, published `NILUG2M`
and `PETEV2G` may appear as `NILU2M` and `PETE2G`.

## Keys without the cycle digit

The digit in a SID or STAR name changes with most AIRAC cycles: Frankfurt's MARUN 5E
in the bundled database is MARUN 6E in the latest. A `sids` or `stars` key can leave
it out. Write the fix as published, a dot, then the route letter: `MARUN.E`. The game
uses the one procedure in the loaded database that ends (SID) or starts (STAR) at that
fix with that letter, whether it is stored as `MARUN6E` or `MARU6E`. Under a runway
end, it must also serve that runway. If no procedure or more than one matches, the game
writes the key to the log and spawns nothing from it. Exact names still work and win
over a key for the same procedure.

Game versions without this feature read `MARUN.E` as a name that matches nothing. For
now, put a document with these keys in both `bundled` and `latest` under
`airac_overrides` ([[AIRAC Variants]]), and keep exact names in the shared default.
The validator refuses these keys in the shared default.
[EDDF](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/E/ED/EDGG/EDDF_TMA/EDDF/procedure_options.json)
is the example.

## Where the files go

Put `procedure_options.json` in the repository **airport folder**, after the terminal scope.
Example: `V/VA/VABF/MUMBAI_TMA/VABB/procedure_options.json`.
The local test copy instead uses `community\procedure_options\local\<ICAO>.json`; see [[Test Locally#airport-drop-ins]].

## Example

This Mumbai example sets an initial climb only. Omitting empty procedure buckets does not disable any procedures.

[Source example](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/V/VA/VABF/MUMBAI_TMA/VABB/procedure_options.json)

```json
{
  "airport": "VABB",
  "schema_version": 1,
  "airac_min": 2609,
  "defaults": {
    "init_climb": 9000
  }
}
```

## The fields

<!-- modding-schema-fields:start:procedure_options -->
<!-- Generated from config/modding_schemas/procedure_options.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema_version` | integer (1..) | No | airport | Procedure options document format version checked by community manifest tooling. |
| `airac_min` | integer (1..) | No | airport | Minimum AIRAC cycle (YYCC) for which these procedure options were authored. |
| `airport` | string | Yes | airport | ICAO code of the airport these procedure options govern. |
| `defaults` | object | No | airport | Airport-wide fallback defaults for spawn availability and initial climb. |
| `defaults.spawn_enabled` | boolean | No | airport | Whether unlisted procedures spawn by default (true when omitted). |
| `defaults.init_climb` | integer (1..) | No | airport | Airport-wide default SID initial climb altitude in feet. |
| `stars` | map of object | No | airport | Per-STAR spawn enablement and join_from overrides keyed by procedure ident or route key. |
| `stars.<IDENT>.spawn_enabled` | boolean | No | airport | Enables or disables automatic arrival spawning on this STAR. |
| `stars.<IDENT>.join_from` | list of string | No | airport | Filed entry fixes from which auto-traffic joins this STAR. |
| `sids` | map of object | No | airport | Per-SID spawn, initial climb, eligibility, and climb-variant rules. |
| `sids.<IDENT>.spawn_enabled` | boolean | No | airport | Enables or disables automatic departure spawning on this SID. |
| `sids.<IDENT>.init_climb` | integer (1..) | No | airport | Initial cleared climb altitude in feet for departures assigned this SID. |
| `sids.<IDENT>.only_for` | object | No | airport | Restricts this SID exclusively to matching aircraft types or wake categories. |
| `sids.<IDENT>.only_for.types` | list of string | No | airport | Allowed ICAO aircraft type codes for this SID. |
| `sids.<IDENT>.only_for.wake_categories` | list of enum (`L`, `M`, `H`, `J`) | No | airport | Allowed ICAO wake turbulence classes (L, M, H, J) for this SID. |
| `sids.<IDENT>.not_for` | object | No | airport | Excludes matching aircraft types or wake categories from this SID. |
| `sids.<IDENT>.not_for.types` | list of string | No | airport | Excluded ICAO aircraft type codes for this SID. |
| `sids.<IDENT>.not_for.wake_categories` | list of enum (`L`, `M`, `H`, `J`) | No | airport | Excluded ICAO wake turbulence classes (L, M, H, J) for this SID. |
| `sids.<IDENT>.climb_variants` | list of object | No | airport | Curated alternate SID departure geometries selectable automatically by rule. |
| `sids.<IDENT>.climb_variants[].id` | string | Yes | airport | Short identifier for this climb variant. |
| `sids.<IDENT>.climb_variants[].display_name` | string | No | airport | Display name of the climb variant. |
| `sids.<IDENT>.climb_variants[].runways` | list of string | No | airport | Runway ends to which this climb variant applies. |
| `sids.<IDENT>.climb_variants[].auto_rule` | object | Yes | airport | Condition selecting this climb variant for a departure flight. |
| `sids.<IDENT>.climb_variants[].auto_rule.kind` | enum (`route_contains`, `aircraft_type`, `utc_window`, `fallback`) | Yes | airport | Matcher type used to evaluate the climb variant rule. |
| `sids.<IDENT>.climb_variants[].auto_rule.values` | list of string | No | airport | Route tokens or aircraft types matched by route_contains/aircraft_type. |
| `sids.<IDENT>.climb_variants[].auto_rule.start_minute` | integer (0..1440) | No | airport | UTC window start minute of day (0-1439) for utc_window auto_rule. |
| `sids.<IDENT>.climb_variants[].auto_rule.end_minute` | integer (0..1440) | No | airport | UTC window end minute of day (0-1440) for utc_window auto_rule. |
| `sids.<IDENT>.climb_variants[].legs` | list of object | Yes | airport | Ordered ARINC-style leg sequence defining the climb variant path. |
| `sids.<IDENT>.climb_variants[].legs[].path_term` | string | No | airport | ARINC 424 path terminator (defaults to TF). |
| `sids.<IDENT>.climb_variants[].legs[].ident` | string | No | airport | Terminating waypoint or navaid ident for this leg. |
| `sids.<IDENT>.climb_variants[].legs[].course` | number (0..360) | No | airport | Magnetic course or heading in degrees. |
| `sids.<IDENT>.climb_variants[].legs[].turn_direction` | string | No | airport | Turn direction code (e.g. L or R). |
| `sids.<IDENT>.climb_variants[].legs[].altitude_description` | string | No | airport | ARINC altitude constraint descriptor (+, -, @, B). |
| `sids.<IDENT>.climb_variants[].legs[].altitude1` | integer (0..) | No | airport | Primary altitude constraint in feet. |
| `sids.<IDENT>.climb_variants[].legs[].altitude2` | integer (0..) | No | airport | Secondary altitude constraint in feet (for B/between). |
| `sids.<IDENT>.climb_variants[].legs[].speed_limit` | integer (0..) | No | airport | IAS speed limit in knots. |
| `sids.<IDENT>.climb_variants[].legs[].speed_limit_description` | string | No | airport | Speed limit constraint descriptor. |
| `sids.<IDENT>.climb_variants[].legs[].recommended_navaid` | string | No | airport | Reference VOR/DME navaid ident for the leg. |
| `sids.<IDENT>.climb_variants[].legs[].distance_nm` | number (0..) | No | airport | Leg or DME distance in nautical miles. |
| `sids.<IDENT>.climb_variants[].legs[].endpoint` | object | No | airport | Radial/DME point definition when the leg terminates at a synthetic point. |
| `sids.<IDENT>.climb_variants[].legs[].endpoint.kind` | enum (`radial_dme`) | Yes | airport | Endpoint construction rule (radial_dme). |
| `sids.<IDENT>.climb_variants[].legs[].endpoint.navaid` | string | Yes | airport | Reference navaid ident for radial/DME placement. |
| `sids.<IDENT>.climb_variants[].legs[].endpoint.radial` | number (0..360) | Yes | airport | Magnetic radial from navaid in degrees. |
| `sids.<IDENT>.climb_variants[].legs[].endpoint.distance_nm` | number (0..) | Yes | airport | DME distance from navaid in nautical miles. |
| `sids.<IDENT>.climb_variants[].legs[].crossing` | object | No | airport | Synthetic crossing point computed before terminating this leg. |
| `sids.<IDENT>.climb_variants[].legs[].crossing.id` | string | No | airport | Suffix identifier for the synthesized crossing waypoint. |
| `sids.<IDENT>.climb_variants[].legs[].crossing.altitude_description` | string | No | airport | Altitude constraint descriptor at the crossing. |
| `sids.<IDENT>.climb_variants[].legs[].crossing.altitude1` | integer (0..) | No | airport | Primary crossing altitude in feet. |
| `sids.<IDENT>.climb_variants[].legs[].crossing.altitude2` | integer (0..) | No | airport | Secondary crossing altitude in feet. |
| `sids.<IDENT>.climb_variants[].legs[].crossing.first_of` | list of object | Yes | airport | Candidate intercept geometries; the closest valid intersection along track wins. |
| `sids.<IDENT>.climb_variants[].legs[].crossing.first_of[].kind` | enum (`dme`, `radial`) | Yes | airport | Intercept geometry kind (dme arc or radial). |
| `sids.<IDENT>.climb_variants[].legs[].crossing.first_of[].navaid` | string | Yes | airport | Navaid ident for the intercept check. |
| `sids.<IDENT>.climb_variants[].legs[].crossing.first_of[].distance_nm` | number (0..) | No | airport | DME distance in NM when kind is dme. |
| `sids.<IDENT>.climb_variants[].legs[].crossing.first_of[].radial` | number (0..360) | No | airport | Magnetic radial in degrees when kind is radial. |
| `sids.<IDENT>.climb_variants[].legs[].containment` | list of object | No | airport | Geometry containment assertions checked by community tooling on a climb variant leg. |
| `sids.<IDENT>.climb_variants[].legs[].containment[].kind` | enum (`east_of_radial`, `max_dme`) | Yes | airport | Containment assertion type (east_of_radial or max_dme). |
| `sids.<IDENT>.climb_variants[].legs[].containment[].navaid` | string | Yes | airport | Reference navaid ident for the containment assertion. |
| `sids.<IDENT>.climb_variants[].legs[].containment[].radial` | number (0..360) | No (kind is east_of_radial) | airport | Boundary radial in degrees when kind is east_of_radial. |
| `sids.<IDENT>.climb_variants[].legs[].containment[].distance_nm` | number (0..) | No (kind is max_dme) | airport | Maximum DME distance in NM when kind is max_dme. |
| `iaps` | map of object | No | airport | Per-instrument-approach spawn enablement overrides. |
| `iaps.<IDENT>.spawn_enabled` | boolean | No | airport | Enables or disables automatic traffic assignment of this approach. |
| `transitions` | object | No | airport | Approach transition feeder availability overrides and blanket flag. |
| `transitions.spawn_enabled` | boolean | No | airport | Blanket default determining whether named approach feeder transitions spawn. |
| `transitions.<IDENT>.spawn_enabled` | boolean | No | airport | Per-transition override enabling or disabling an approach feeder. |
| `runway_ends` | map of object | No | airport | Per-runway-end (e.g. 24L, 36R) override tiers checked after runway_configs. |
| `runway_ends.<RWY>.init_climb` | integer (1..) | No | airport | Runway-end blanket initial climb altitude in feet. |
| `runway_ends.<RWY>.only_for` | object | No | airport | Restricts departures on this runway end exclusively to matching aircraft types or wake categories. |
| `runway_ends.<RWY>.only_for.types` | list of string | No | airport | Allowed ICAO aircraft type codes for departures on this runway end. |
| `runway_ends.<RWY>.only_for.wake_categories` | list of enum (`L`, `M`, `H`, `J`) | No | airport | Allowed ICAO wake turbulence classes (L, M, H, J) for departures on this runway end. |
| `runway_ends.<RWY>.not_for` | object | No | airport | Excludes matching aircraft types or wake categories from departures on this runway end. |
| `runway_ends.<RWY>.not_for.types` | list of string | No | airport | Excluded ICAO aircraft type codes for departures on this runway end. |
| `runway_ends.<RWY>.not_for.wake_categories` | list of enum (`L`, `M`, `H`, `J`) | No | airport | Excluded ICAO wake turbulence classes (L, M, H, J) for departures on this runway end. |
| `runway_ends.<RWY>.stars` | map of object | No | airport | Per-STAR overrides active when this runway end is in use. |
| `runway_ends.<RWY>.sids` | map of object | No | airport | Per-SID overrides active when this runway end is in use. |
| `runway_ends.<RWY>.iaps` | map of object | No | airport | Per-IAP overrides active when this runway end is in use. |
| `runway_ends.<RWY>.transitions` | object | No | airport | Per-transition overrides and blanket flag active for this runway end. |
| `runway_configs` | map of object | No | airport | Highest-priority file overrides keyed by runway_configs preset ID. |
| `runway_configs.<CONFIG_ID>.init_climb` | integer (1..) | No | airport | Runway-configuration blanket initial climb altitude in feet. |
| `runway_configs.<CONFIG_ID>.stars` | map of object | No | airport | Per-STAR overrides active under this runway configuration. |
| `runway_configs.<CONFIG_ID>.sids` | map of object | No | airport | Per-SID overrides active under this runway configuration. |
| `runway_configs.<CONFIG_ID>.iaps` | map of object | No | airport | Per-IAP overrides active under this runway configuration. |
| `runway_configs.<CONFIG_ID>.transitions` | object | No | airport | Per-transition overrides and blanket flag active under this runway configuration. |
<!-- modding-schema-fields:end:procedure_options -->

## Steps

1. Choose whether to curate spawn selection, initial climbs, or both. Leave `spawn_enabled` out if you only need climbs.
2. Add airport-wide exceptions under `stars`, `sids`, or `iaps`.
3. Add runway-end exceptions under `runway_ends` only where needed.
4. Add configuration-specific exceptions under `runway_configs` using ids from [[Runway Configs]].
5. Add `init_climb` where a published initial climb should be applied.
6. Add a `transitions` block only to withhold rarely-flown approach feeders.
7. Omit groups you do not curate; an empty `{}` publishes nothing.

Procedure and feeder keys are matched without regard to case, so you may write
the whole file in lower case if you prefer.

The per-direction block is `runway_ends`, keyed by a runway end such as `24L`. The per-configuration block is
`runway_configs`, keyed by a configuration id such as `DOMINANT_02`. The older key names, and the SID fields
aircraft_types and share, are not read by the game at all: a file that still carries them is rewritten the
first time the game loads it, and a file you send is converted by the community tools.

## Test locally

Follow [[Test Locally]] for installation and cleanup. Check the Community procedures readout and its source tooltip. In PROCS, use community choices when testing spawn selections; your personal picks change that mode. Check runway-start departure clearances separately from airborne spawns.

## Validate

From the community clone root:

```powershell
python tools/procedure_options_manifest.py --validate-sources
```

- Confirm `schema_version` is `1`.
- Confirm every procedure, runway, and configuration key exists.
- Start sessions with each runway configuration.
- Verify spawned routes use only enabled procedures.
- Read back a departure clearance and confirm the initial climb altitude.

A successful check reports validated content. If it fails, fix the named file/field; see [[Troubleshooting]].

## Submit

Follow [[Validate and Submit]]. Include the source evidence and what you checked in-game. Do not commit local test flags or generated manifests.

## Precedence

Start with `defaults`, then add broad procedure overrides. Add runway-end or
configuration overrides only where behavior differs.

```mermaid
flowchart LR
    D[defaults] --> G[global SID / STAR / IAP]
    G --> R[runway-end override]
    R --> C[configuration override]
```

A procedure entry holds any of these keys:

| Key | Type | Purpose |
|---|---|---|
| `spawn_enabled` | boolean | May spawned traffic be assigned this procedure |
| `init_climb` | integer | Initial climb altitude in feet (SIDs, `defaults`, or as a blanket directly on a `runway_ends`/`runway_configs` entry) |
| `only_for` | object | SIDs or `runway_ends` entries: restrict exclusively to matching aircraft types or wake categories |
| `not_for` | object | SIDs or `runway_ends` entries: exclude matching aircraft types or wake categories |
| `climb_variants` | array | Named climb choices for one SID — see [Climb variants](#climb-variants) |
| `join_from` | array | STARs only: fixes whose arrivals join this STAR although it does not start there — see [Joining a STAR from another fix](#joining-a-star-from-another-fix) |

An entry may carry `init_climb` alone. Omitting `spawn_enabled` inherits
`defaults.spawn_enabled`, and omitting that leaves the procedure enabled — a file
that only sets initial climbs changes no spawn behavior.

Selection applies to spawned traffic only. The controller can always assign any
published procedure by voice or from the interface.

## What this file changes in the game

- `init_climb` applies to departures that start on the runway. Flights that
  spawn already airborne keep their planned climb.
- An empty bucket such as `"stars": {}` publishes nothing: every arrival follows
  `defaults.spawn_enabled` (enabled unless that default is `false`). Omit empty
  buckets rather than shipping them.
- An identifier that matches no procedure in the navigation data is a silent
  no-op. Example: `DUQQ3Q` was written for Barcelona, where the real identifier
  is `DUQI3Q`.
- `airac_min` is descriptive only. The game does not enforce it.
- When no initial climb is authored, current game code uses a SID restriction or its
  built-in initial-clearance fallback, bounded by practical altitude and cruise. Older builds
  can differ; record the build used for testing rather than relying on a channel name.

## Initial climb

`init_climb` is the altitude departures are cleared to on first contact, in feet.
It follows its own precedence, independent of the player's PROCS spawn selection:

```mermaid
flowchart LR
    C[configuration SID] --> R[runway-end SID]
    R --> CB[configuration blanket]
    CB --> RB[runway-end blanket]
    RB --> G[global SID]
    G --> D[defaults]
    D --> A[built-in initial clearance]
```

The first positive value wins. A **blanket** is an `init_climb` written directly
on a `runway_ends` or `runway_configs` entry — one value for every departure off that
direction or configuration, with no per-SID entries needed. An explicit
`init_climb` written for a specific SID still wins over any blanket.

With no value anywhere, the game uses its built-in initial-clearance behavior described above.

Copenhagen's file sets blankets only: 7,000 ft off 04L, 04R, 22L and 22R, and 4,000 ft off 12 and 30.

[Source example](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/E/EK/EKDK/COPENHAGEN_TMA/EKCH/procedure_options.json)

```json
{
  "airport": "EKCH",
  "schema_version": 1,
  "runway_ends": {
    "04L": { "init_climb": 7000 },
    "04R": { "init_climb": 7000 },
    "12": { "init_climb": 4000 },
    "22L": { "init_climb": 7000 },
    "22R": { "init_climb": 7000 },
    "30": { "init_climb": 4000 }
  }
}
```

Precedence illustration only; these combined values are not an operational airport configuration.

```json
{
  "airport": "RCTP",
  "schema_version": 1,
  "airac_min": 2503,
  "defaults": { "spawn_enabled": true, "init_climb": 3000 },
  "sids": { "CHAL1A": { "init_climb": 4000 } },
  "runway_ends": {
    "05R": { "init_climb": 4500, "sids": { "CHAL1A": { "init_climb": 5000 } } }
  },
  "runway_configs": { "WEST": { "init_climb": 6000 } }
}
```

Reading the example: `CHAL1A` off runway 05R climbs to 5000 (explicit SID entry);
any other departure off 05R climbs to 4500 (runway-end blanket); under the `WEST`
configuration everything climbs to 6000 unless a more specific entry exists;
everywhere else departures use the global or default values.

## Approach transitions

Approach feeders (IAP transitions) live in their own `transitions` block, allowed
at the top level and under any `runway_ends` or `runway_configs` entry. It takes a blanket
`spawn_enabled` that covers every feeder at once, plus per-feeder entries keyed by
transition identifier.

Disabled feeders keep generated arrivals off rarely-flown entries — they fly the
arrival and are vectored to final instead. The final approach itself is never
withheld.

Partial example: merge this `transitions` member into a complete airport document.

```json
{
  "transitions": {
    "spawn_enabled": false,
    "LBU25": { "spawn_enabled": true }
  }
}
```

## Joining a STAR from another fix

Some airports publish a filing rule that sends traffic from the end of an airway
to a STAR that starts somewhere else. Singapore is one: arrivals on A464 file
ARAMA, then fly direct to TEBUN to join the TEBUN STAR (AIP Singapore AD 2 WSSS
19.2.1). A `join_from` list on the STAR models that rule:

```json
{
  "stars": {
    "TEBU1A": { "join_from": ["ARAMA"] },
    "TEBU1B": { "join_from": ["ARAMA"] }
  }
}
```

A spawned arrival whose route ends at a listed fix flies direct to the STAR's
first fix and follows that STAR. The joined STAR wins over STARs that start at
the listed fix, so the ARAMA STARs need no `spawn_enabled: false`. The player can
still clear them by voice. If every joined STAR is disabled or fits no active
runway, arrivals fall back to the STARs that start at the listed fix.

`join_from` is allowed only on STAR entries, at the top level and under a runway end
or configuration. The most specific entry that names `join_from` decides, and an
empty list (`"join_from": []`) switches it off for that runway or configuration.
It applies when the airport is the one you control.

## SID eligibility

When several SIDs leave the same runway for the same exit fix, a SID entry may carry `only_for` and/or `not_for` (at
the configuration, runway-end, or top-level `sids` tier; configuration overrides runway end, which overrides global)
to decide which flights fly each SID without percentages — the pattern for airports like Berlin Brandenburg (EDDB),
where M SIDs off 24R start at 4000 ft for light aircraft while standard SIDs start at 5000 ft:

```json
{
  "sids": {
    "ARSA3M": { "only_for": { "wake_categories": ["L"] }, "init_climb": 4000 }
  }
}
```

Both `only_for` and `not_for` have a fixed object shape with two optional list keys:

- `types`: array of ICAO aircraft type designators (e.g. `["A388", "B748"]`)
- `wake_categories`: array of ICAO wake letters (`L`, `M`, `H`, `J`)

Both `types` and `wake_categories` must always be arrays, never a single string; malformed values warn once naming the SID and are ignored. An aircraft matches a rule when its type is in `types` OR its wake category is in `wake_categories`.

- `not_for`: matching aircraft never fly this SID. If exclusions leave no eligible SID at that exit, the flight follows the empty-pool fallback without resurrecting switched-off SIDs.
- `only_for`: only matching aircraft fly this SID, and a matching aircraft takes it over same-runway, same-exit siblings even when `spawn_enabled` is `false` (unless a player override turns it off or `not_for` excludes the flight).
- After eligibility, remaining eligible siblings leaving that runway for the same exit fix split evenly per flight by callsign.

Madrid's X SIDs are the published example: `"SIE1X": {"spawn_enabled": false, "only_for": {"types": ["A388", ...]}}`
in `L/LE/LECM/LECM_R2/MADRID_TMA/LEMD/procedure_options.json`.

These rules affect auto-traffic only — never what the controller may assign by voice.

## Climb variants

A `climb_variants` array on a **top-level `sids` entry** publishes named climb
choices for one SID, each with its own legs — the pattern for airports where one
procedure identifier covers several distinct initial climbs (Kennedy's
Breezy Point, Canarsie, Gateway, and Idlewild climbs on JFK5). Each variant
appears as its own row in the procedure selector and route preview.

Declare variants only on the airport-wide `sids` entry. Copies under a runway end or
configuration validate but are not read.

| Variant key | Type | Purpose |
|---|---|---|
| `id` | string | Unique identifier within the SID |
| `display_name` | string | Row label in the procedure selector |
| runways | array | Runway tokens this climb serves, e.g. `["31L", "31R"]` |
| `auto_rule` | object | Which flights get it — see below |
| `legs` | array | The climb itself, in order |

Variants are tested in file order and the first matching `auto_rule` wins, so the
last variant must be `{"kind": "fallback"}` and nothing else may be.

| `auto_rule.kind` | Fields | Matches when |
|---|---|---|
| `route_contains` | `values` | The filed route contains any listed fix |
| `aircraft_type` | `values` | The aircraft type equals any listed type |
| `utc_window` | `start_minute`, `end_minute` | Session UTC time is inside the window (0–1439; wraps past midnight) |
| `fallback` | — | Always; required exactly once, last |

Legs use ARINC leg types `IF`, `TF`, `DF`, `CF`, `CA`, `VA`, `VM`, `FM`, with
`course` required for `CA`, `VA`, `VM`, `FM`, and `CF`. Optional per leg:
`ident`, `turn_direction` (`L`/`R`), `altitude_description` (`+`, `-`, `@`, `B`),
`altitude1`, `altitude2`, `speed_limit`, `distance_nm`, `recommended_navaid`, an
`endpoint` (`radial_dme` from a navaid), and a `crossing` — a synthetic fix at
whichever of at least two `first_of` alternatives (`dme` or `radial`) comes first
along the leg, used to place a published "cross at" restriction that has no fix
of its own.

Partial example: this member belongs inside the top-level `sids` object.

```text
"JFK5": {
  "init_climb": 5000,
  "climb_variants": [
    {
      "id": "BREEZY_POINT",
      "display_name": "BREEZY POINT",
      "runways": ["31L", "31R"],
      "auto_rule": { "kind": "route_contains", "values": ["RNGRR"] },
      "legs": [
        { "path_term": "CA", "course": 314, "altitude_description": "+", "altitude1": 420 },
        { "path_term": "DF", "ident": "CRI", "turn_direction": "L" },
        { "path_term": "FM", "ident": "RNGRR", "course": 223 }
      ]
    },
    {
      "id": "CANARSIE",
      "display_name": "CANARSIE",
      "runways": ["31L", "31R"],
      "auto_rule": { "kind": "fallback" },
      "legs": [
        { "path_term": "CA", "course": 314, "altitude_description": "+", "altitude1": 420 },
        { "path_term": "DF", "ident": "CRI", "turn_direction": "L" }
      ]
    }
  ]
}
```

A leg may also carry a `containment` array (`east_of_radial` / `max_dme`). It
validates today but the game does not yet fly against it, so do not rely on it to
keep a climb inside protected airspace — shape the legs themselves instead.

## Common mistakes

- Using a full procedure name when navigation data uses an abbreviated key.
- Setting `defaults.spawn_enabled` to `false` and forgetting to enable an ordinary procedure.
- Copying an AIRAC minimum that predates the procedure revision.
- Writing a runway configuration name instead of its short `id`.
- Writing `init_climb` as a flight level or a decimal — it is whole feet.
- Expecting a blanket to override an explicit `init_climb` written for the same SID — the explicit entry wins.
- Placing `climb_variants` under a runway end or configuration, where it is not read.
- Leaving `%APPDATA%\VoiceATCSimulator\community\local_override.json` set to
  `true` and expecting merged files to arrive — that switch pauses participating
  community datasets; the New Session screen shows
  **Community updates paused** while it is on.
- Shipping empty buckets and expecting them to restrict anything.

Return to [[Home]] or [[Test Locally]].
