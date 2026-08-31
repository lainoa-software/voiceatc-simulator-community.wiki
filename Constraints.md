# Override procedure constraints

![Level: Advanced](https://img.shields.io/badge/level-advanced-amber)

Create `constraints.json` in an [[Airport]] folder only when the navigation
source lacks a published STAR constraint or contains an incorrect one.

> [!WARNING]
> Constraints change aircraft vertical behavior. Use a current chart and check
> the result in game.

## Prerequisites

- Confirm the airport, STAR, fix, and applicable AIRAC.
- Verify that the bundled navigation data is actually wrong or incomplete.
- Know whether the chart says at, above, below, or between.

## Schema

| Key | Type | Purpose |
|---|---|---|
| `airport` | string | Airport ICAO code |
| `airac_min` | number | First AIRAC cycle to which the override applies |
| `stars` | object | STAR identifiers |
| STAR child key | object | Fix identifiers on that STAR |
| `altitude.type` | string | `at`, `at_or_above`, `at_or_below`, or `between` |
| `altitude.ft` | number | Altitude for all types except `between` |
| `altitude.min_ft` | number | Lower bound for `between` |
| `altitude.max_ft` | number | Upper bound for `between` |

## Example

```json
{
  "airport": "RCTP",
  "airac_min": 2604,
  "stars": {
    "GRAC1A": {
      "GRACE": {
        "altitude": {
          "type": "at",
          "ft": 20000
        }
      }
    },
    "GRAC1B": {
      "GRACE": {
        "altitude": {
          "type": "at",
          "ft": 14000
        }
      }
    },
    "DRAK1A": {
      "DRAKE": {
        "altitude": {
          "type": "at_or_above",
          "ft": 20000
        }
      }
    },
    "DRAK1B": {
      "DRAKE": {
        "altitude": {
          "type": "between",
          "max_ft": 14000,
          "min_ft": 11000
        }
      }
    }
  }
}
```

## Steps

1. Set `airport` and `airac_min`.
2. Add the abbreviated STAR identifier.
3. Add the exact fix identifier.
4. Add one `altitude` object.
5. Use `ft` for a single boundary, or both `min_ft` and `max_ft` for `between`.

## Validate

```text
python tools/constraints_manifest.py --validate-sources
```

- Confirm every STAR and fix exists in the target AIRAC.
- Compare each value with the source chart.
- Spawn or route an arrival on every changed STAR.
- Inspect the route and vertical profile for the expected restriction.

## Common mistakes

- Using `ft` together with `type: "between"`.
- Reversing `min_ft` and `max_ft`.
- Applying an old chart to a newer AIRAC.
- Correcting a full procedure name when the game uses an abbreviated identifier.

Next: [[Procedure Options]], or finish with [[Validate and Submit]].