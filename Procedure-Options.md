# Choose procedures for each flow

![Level: Core](https://img.shields.io/badge/level-core-blue)

Create `procedure_options.json` in an [[Airport]] folder to control which SIDs,
STARs, and approaches may be assigned to spawned traffic.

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
| `defaults.spawn_enabled` | boolean | Fallback for procedures not listed |
| `stars`, `sids`, `iaps` | object | Airport-wide overrides by identifier |
| `runways` | object | Overrides by runway identifier |
| `configs` | object | Overrides by runway-configuration ID |

Every procedure entry contains `"spawn_enabled": true` or `false`.

## Example

```json
{
  "airport": "EDDF",
  "schema_version": 1,
  "airac_min": 2606,
  "defaults": { "spawn_enabled": false },
  "stars": {},
  "sids": {},
  "iaps": {},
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
5. Keep empty groups as `{}` when they improve readability.

## Validate

- Parse the file as JSON.
- Confirm `schema_version` is `1`.
- Confirm every procedure, runway, and configuration key exists.
- Start sessions with each runway configuration.
- Verify spawned routes use only enabled procedures.

## Common mistakes

- Using a full procedure name when navigation data uses an abbreviated key.
- Setting `defaults` to `false` and forgetting to enable an ordinary procedure.
- Copying an AIRAC minimum that predates the procedure revision.
- Writing a runway configuration name instead of its short `id`.

Next: [[Constraints]] for corrections to published altitude restrictions.