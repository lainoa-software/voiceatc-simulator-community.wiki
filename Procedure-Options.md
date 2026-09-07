# Choose procedures for each flow

![Level: Core](https://img.shields.io/badge/level-core-blue)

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

## Precedence

Start with `defaults`, then add broad procedure overrides. Add runway or
configuration overrides only where behavior differs.

```mermaid
flowchart LR
    D[defaults] --> G[global SID / STAR / IAP]
    G --> R[runway override]
    R --> C[configuration override]
```

## Schema

| Key | Type | Purpose |
|---|---|---|
| `airport` | string | Airport ICAO code |
| `schema_version` | number | Use `1` |
| `airac_min` | number | First AIRAC cycle to which the file applies |
| `defaults` | object | Fallback entry for procedures not listed |
| `stars`, `sids`, `iaps` | object | Airport-wide overrides by identifier |
| `transitions` | object | Approach feeder overrides — see below |
| `runways` | object | Overrides by runway identifier |
| `configs` | object | Overrides by runway-configuration ID |

A procedure entry holds any of these keys:

| Key | Type | Purpose |
|---|---|---|
| `spawn_enabled` | boolean | May spawned traffic be assigned this procedure |
| `init_climb` | integer | Initial climb altitude in feet (SIDs and `defaults`) |
| `climb_variants` | array | Named climb choices for one SID — see [Climb variants](#climb-variants) |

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
- On the Steam stable build a missing initial climb still clears departures to
  cruise. Closed beta uses the SID restriction, or 10,000 ft.

## Initial climb

`init_climb` is the altitude departures are cleared to on first contact, in feet.
It follows its own precedence, independent of the player's PROCS spawn selection:

```mermaid
flowchart LR
    C[configs SID] --> R[runways SID]
    R --> G[global SID]
    G --> D[defaults]
    D --> A[airport cruise fallback]
```

The first positive value wins. With no value anywhere, departures keep the
built-in behavior and climb toward their cruise level.

```json
{
  "airport": "RCTP",
  "schema_version": 1,
  "airac_min": 2503,
  "defaults": { "spawn_enabled": true, "init_climb": 3000 },
  "sids": { "CHAL1A": { "init_climb": 4000 } },
  "runways": { "05R": { "sids": { "CHAL1A": { "init_climb": 5000 } } } }
}
```

## Approach transitions

Approach feeders (IAP transitions) live in their own `transitions` block, allowed
at the top level and under any `runways` entry. It takes a blanket
`spawn_enabled` that covers every feeder at once, plus per-feeder entries keyed by
transition identifier.

Disabled feeders keep generated arrivals off rarely-flown entries — they fly the
arrival and are vectored to final instead. The final approach itself is never
withheld.

```json
{
  "transitions": {
    "spawn_enabled": false,
    "LBU25": { "spawn_enabled": true }
  }
}
```

## Climb variants

![Level: Advanced](https://img.shields.io/badge/level-advanced-orange)

A `climb_variants` array on a **top-level `sids` entry** publishes named climb
choices for one SID, each with its own legs — the pattern for airports where one
procedure identifier covers several distinct initial climbs (Kennedy's
Breezy Point, Canarsie, Gateway, and Idlewild climbs on JFK5). Each variant
appears as its own row in the procedure selector and route preview.

Declare variants only on the airport-wide `sids` entry. Copies under `runways` or
`configs` validate but are not read.

| Variant key | Type | Purpose |
|---|---|---|
| `id` | string | Unique identifier within the SID |
| `display_name` | string | Row label in the procedure selector |
| `runways` | array | Runway tokens this climb serves, e.g. `["31L", "31R"]` |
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

```json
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

## Example

```json
{
  "airport": "EDDF",
  "schema_version": 1,
  "airac_min": 2606,
  "defaults": { "spawn_enabled": false },
  "runways": {
    "25C": {
      "sids": {
        "MARU3W": { "spawn_enabled": true },
        "OBOK3W": { "spawn_enabled": true },
        "TOBA3W": { "spawn_enabled": true }
      }
    },
    "07C": {
      "sids": {
        "MARU6E": { "spawn_enabled": true },
        "OBOK2E": { "spawn_enabled": true },
        "TOBA2D": { "spawn_enabled": true }
      }
    },
    "18": {
      "sids": {
        "ANEK2L": { "spawn_enabled": true },
        "CIND8S": { "spawn_enabled": true },
        "SOBR2L": { "spawn_enabled": true }
      }
    }
  },
  "configs": {
    "25": {
      "sids": {
        "SULU4D": { "spawn_enabled": true }
      },
      "stars": {
        "DIXA1A": { "spawn_enabled": true },
        "IMCO1A": { "spawn_enabled": true },
        "DEBH1B": { "spawn_enabled": true },
        "EMPA5B": { "spawn_enabled": true },
        "KERA5A": { "spawn_enabled": true },
        "RASV1A": { "spawn_enabled": true },
        "ROLI5A": { "spawn_enabled": true }
      }
    },
    "07": {
      "sids": {
        "SULU7S": { "spawn_enabled": true }
      },
      "stars": {
        "DIXA1D": { "spawn_enabled": true },
        "IMCO1D": { "spawn_enabled": true },
        "DEBH1C": { "spawn_enabled": true },
        "EMPA5C": { "spawn_enabled": true },
        "KERA5D": { "spawn_enabled": true },
        "RASV1D": { "spawn_enabled": true },
        "ROLI5D": { "spawn_enabled": true }
      }
    }
  }
}
```

## Steps

1. Set `defaults.spawn_enabled`.
2. Add airport-wide exceptions under `stars`, `sids`, or `iaps`.
3. Add runway-specific exceptions only where needed.
4. Add configuration-specific exceptions using IDs from `runway_configs.json`.
5. Add `init_climb` where the published initial climb differs from cruise.
6. Add a `transitions` block only to withhold rarely-flown approach feeders.
7. Omit groups you do not curate; an empty `{}` publishes nothing.

Procedure and feeder keys are matched without regard to case, so you may write
the whole file in lower case if you prefer.

## Validate

```text
python tools/procedure_options_manifest.py --validate-only
```

- Confirm `schema_version` is `1`.
- Confirm every procedure, runway, and configuration key exists.
- Start sessions with each runway configuration.
- Verify spawned routes use only enabled procedures.
- Read back a departure clearance and confirm the initial climb altitude.

Test it in your game:

- Copy the file to
  `%APPDATA%\VoiceATCSimulator\community\procedure_options\local\<ICAO>.json`.
  That drop-in is read even with the local override on.
- Restart the game and start a session at the airport.
- Confirm the New Session airport card says **Community procedures**.
- Grep the log for `[ProcedureOptionsSync] lookup airport=<ICAO> source=dropin`
  and `[ProcedureOptions] <ICAO>/sids…spawn-disabled dropped`.
- With `local_override.json` set to `true` the game also discovers repo-layout
  copies under `community\procedure_options\<hierarchy>\` (closed beta
  2026-09-07 onward).

## Common mistakes

- Using a full procedure name when navigation data uses an abbreviated key.
- Setting `defaults` to `false` and forgetting to enable an ordinary procedure.
- Copying an AIRAC minimum that predates the procedure revision.
- Writing a runway configuration name instead of its short `id`.
- Writing `init_climb` as a flight level or a decimal — it is whole feet.
- Placing `climb_variants` under `runways` or `configs`, where it is not read.
- Leaving `%APPDATA%\VoiceATCSimulator\community\local_override.json` set to
  `true` and expecting merged files to arrive — that switch pauses every
  community download except routes; the New Session screen shows
  **Community updates paused** while it is on.
- Shipping empty buckets and expecting them to restrict anything.

Next: [[Constraints]] for corrections to published altitude restrictions, or
finish with [[Validate and Submit]].