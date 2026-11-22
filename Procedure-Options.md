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
fix with that letter, whether it is stored as `MARUN6E` or `MARU6E`. Under `runways`,
it must also serve that runway. If no procedure or more than one matches, the game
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

## Steps

1. Choose whether to curate spawn selection, initial climbs, or both. Leave `spawn_enabled` out if you only need climbs.
2. Add airport-wide exceptions under `stars`, `sids`, or `iaps`.
3. Add runway-specific exceptions only where needed.
4. Add configuration-specific exceptions using IDs from `runway_configs.json`.
5. Add `init_climb` where a published initial climb should be applied.
6. Add a `transitions` block only to withhold rarely-flown approach feeders.
7. Omit groups you do not curate; an empty `{}` publishes nothing.

Procedure and feeder keys are matched without regard to case, so you may write
the whole file in lower case if you prefer.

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
| `init_climb` | integer | Initial climb altitude in feet (SIDs, `defaults`, or as a blanket directly on a `runways`/`configs` entry) |
| `only_for` | object | SIDs or a `runways` entry: limit it to matching aircraft types or wake categories — see [SID eligibility](#sid-eligibility) and [Runways limited by aircraft type](#runways-limited-by-aircraft-type) |
| `not_for` | object | SIDs or a `runways` entry: exclude matching aircraft types or wake categories — see [SID eligibility](#sid-eligibility) and [Runways limited by aircraft type](#runways-limited-by-aircraft-type) |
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
    C[configs SID] --> R[runways SID]
    R --> CB[config blanket]
    CB --> RB[runway blanket]
    RB --> G[global SID]
    G --> D[defaults]
    D --> A[built-in initial clearance]
```

The first positive value wins. A **blanket** is an `init_climb` written directly
on a `runways` or `configs` entry — one value for every departure off that
direction or configuration, with no per-SID entries needed. An explicit
`init_climb` written for a specific SID still wins over any blanket.

With no value anywhere, the game uses its built-in initial-clearance behavior described above.

Precedence illustration only; these combined values are not an operational airport configuration.

```json
{
  "airport": "RCTP",
  "schema_version": 1,
  "airac_min": 2503,
  "defaults": { "spawn_enabled": true, "init_climb": 3000 },
  "sids": { "CHAL1A": { "init_climb": 4000 } },
  "runways": {
    "05R": { "init_climb": 4500, "sids": { "CHAL1A": { "init_climb": 5000 } } }
  },
  "configs": { "WEST": { "init_climb": 6000 } }
}
```

Reading the example: `CHAL1A` off runway 05R climbs to 5000 (explicit SID entry);
any other departure off 05R climbs to 4500 (runway blanket); under the `WEST`
configuration everything climbs to 6000 unless a more specific entry exists;
everywhere else departures use the global or default values.

## Approach transitions

Approach feeders (IAP transitions) live in their own `transitions` block, allowed
at the top level and under any `runways` entry. It takes a blanket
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

`join_from` is allowed only on STAR entries, at the top level and under `runways`
or `configs`. The most specific entry that names `join_from` decides, and an
empty list (`"join_from": []`) switches it off for that runway or configuration.
It applies when the airport is the one you control.

## SID eligibility

When several SIDs leave the same runway for the same exit fix, a SID entry may carry `only_for` and/or `not_for` (at `configs`, `runways`, or top-level `sids`; config overrides runway, which overrides global) to decide which flights fly each SID without percentages — the pattern for airports like Berlin Brandenburg (EDDB), where M SIDs off 24R start at 4000 ft for light aircraft while standard SIDs start at 5000 ft:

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
- Legacy `aircraft_types` is still read as `only_for.types` (`only_for` wins when both exist) until existing community files migrate; use `only_for.types` in new or updated files.

These rules affect auto-traffic only — never what the controller may assign by voice.

## Runways limited by aircraft type

A `runways` entry may carry `only_for` and `not_for` with the same meaning as on a SID, so a direction receives only the aircraft it serves. This filters departures only, and it applies when the airport is the one you control.

```json
{
  "runways": {
    "09": { "only_for": { "types": ["A220", "A318", "A319", "E190"] } }
  }
}
```

That list is an example, not a shipped airport rule. The shape is the same fixed object as on a SID: optional `types` and `wake_categories` lists, and an aircraft matches when its type is in `types` OR its wake category is in `wake_categories`. A bare string or an unknown key warns once naming the runway and is ignored. A runway without either field admits every aircraft.

- `not_for`: matching aircraft never use this runway.
- `only_for`: only matching aircraft use this runway.
- An aircraft type that no departure runway of the active configuration admits is not scheduled to depart from that airport at all.

Among the runways that admit the flight, a departure takes the one with the fewest other departures within five minutes of its take-off time. That balance is the game's choice, not an airport rule. Ties are settled per flight, so the same session seed makes the same choice every time.

## Climb variants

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
- Placing `climb_variants` under `runways` or `configs`, where it is not read.
- Leaving `%APPDATA%\VoiceATCSimulator\community\local_override.json` set to
  `true` and expecting merged files to arrive — that switch pauses participating
  community datasets; the New Session screen shows
  **Community updates paused** while it is on.
- Shipping empty buckets and expecting them to restrict anything.

Return to [[Home]] or [[Test Locally]].
