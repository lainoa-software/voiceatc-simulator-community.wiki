# Override procedure constraints

Create `constraints.json` in an [[Airport]] folder only when the navigation
source lacks a published STAR constraint or contains an incorrect one.

> [!WARNING]
> Constraints change aircraft vertical behavior. Use a current chart and check
> the result in game.

## Prerequisites

- Confirm the airport, STAR, fix, and applicable AIRAC.
- Verify that the bundled navigation data is actually wrong or incomplete.
- Know whether the chart says at, above, below, or between.

## Where the files go

Put `constraints.json` in the repository **airport folder**, after the terminal scope.
Example: `R/RC/RCAA/TAIPEI_TMA/RCTP/constraints.json`.
The local test copy instead uses `community\constraints\local\<ICAO>.json`; see [[Test Locally#airport-drop-ins]].

## Example

One existing restriction from the source file is shown. Copy the full source when testing the airport; do not replace its other corrections with this excerpt.

[Source example](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/R/RC/RCAA/TAIPEI_TMA/RCTP/constraints.json)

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

## Test locally

Follow [[Test Locally]] for installation and cleanup. Inspect the corrected STAR restriction in the route/vertical profile and follow an arrival through the changed fix. Compare it with the chart and active AIRAC.

## Validate

From the community clone root:

```powershell
python tools/constraints_manifest.py --validate-sources
```

- Confirm every STAR and fix exists in the target AIRAC.
- Compare each value with the source chart.
- Spawn or route an arrival on every changed STAR.
- Inspect the route and vertical profile for the expected restriction.

A successful check reports validated content. If it fails, fix the named file/field; see [[Troubleshooting]].

## Submit

Follow [[Validate and Submit]]. Include the source evidence and what you checked in-game. Do not commit local test flags or generated manifests.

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

## Common mistakes

- Using `ft` together with `type: "between"`.
- Reversing `min_ft` and `max_ft`.
- Applying an old chart to a newer AIRAC.
- Correcting a full procedure name when the game uses an abbreviated identifier.

Return to [[Home]] or [[Test Locally]].
