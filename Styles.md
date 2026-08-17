# Create radar symbols and sizing

![Level: Advanced](https://img.shields.io/badge/level-advanced-amber)

Create `style.json` in a [[Region]] or [[TMA]] folder to define target symbols,
trail dots, line widths, and label connection points. TMA values override the
regional style.

## Prerequisites

- Obtain a reliable display reference.
- Define the matching [[Colours]] profile.
- Understand the local symbol coordinate system.

## Sizing keys

| Key | Type | Purpose |
|---|---|---|
| `symbol_size` | number | Target-symbol scale; `1.0` is 100% |
| `traildot_size` | number | Trail-symbol scale |
| `symbol_line_width` | number | Wireframe line-width scale |

## State keys

`forecast_symbol`, `incoming_symbol`, `assumed_symbol`,
`of_interest_symbol`, `alien_symbol`, `released_symbol`, and
`traildot_symbol` each name an entry in `defined_symbols`.

## Symbol definitions

`defined_symbols` is an object keyed by symbol name.

| Key | Type | Purpose |
|---|---|---|
| `type` | string | `wireframe` or `filled` |
| `draw` | string | Path commands; `M` moves and `L` draws a line |
| `connection_points` | array | Candidate `[x, y]` label attachment points |
| `height` | number | Optional exact size in callsign-row units |

### Exact symbol height (`height`)

`symbol_size` scales a symbol and then adjusts it by eye, so two symbols with the
same scale can end up looking different sizes. `height` sets the size outright
instead: it is a positive number in callsign-row units, where `1.0` means the
symbol's full outer height equals the rendered height of the callsign row. The
symbol is fitted to that number with no further adjustment.

Use it when a symbol must match a real display exactly. Keep the top-level
`symbol_size` and `traildot_size` values in the file as well — older game versions
do not read `height` and fall back to them.

```json
"diamond_crossed": {
  "type": "wireframe",
  "draw": "M 0 -7 L 7 0 L 0 7 L -7 0 L 0 -7",
  "height": 1.0,
  "connection_points": [[0, 0]]
}
```

## Example

```json
{
  "symbol_size": 0.75,
  "traildot_size": 0.15,
  "symbol_line_width": 1.0,
  "forecast_symbol": "square_crossed",
  "incoming_symbol": "square_crossed",
  "assumed_symbol": "diamond_crossed",
  "of_interest_symbol": "square_crossed",
  "alien_symbol": "square_crossed",
  "released_symbol": "square_crossed",
  "traildot_symbol": "diamond_filled",
  "defined_symbols": {
    "diamond_crossed": {
      "type": "wireframe",
      "draw": "M 0 -7 L 7 0 L 0 7 L -7 0 L 0 -7 M 0 -7 L 0 7 M -7 0 L 7 0",
      "connection_points": [[0, 0]]
    },
    "square_crossed": {
      "type": "wireframe",
      "draw": "M -7 0 L 7 0 M 0 -7 L 0 7 M 7 7 L 7 -7 L -7 -7 L -7 7 L 7 7",
      "connection_points": [[0, 0]]
    },
    "diamond_filled": {
      "type": "filled",
      "draw": "M 0 -7 L 7 0 L 0 7 L -7 0",
      "connection_points": [[0, 0]]
    }
  }
}
```

## Steps

1. Copy a working style.
2. Define each custom symbol once.
3. Assign a symbol name to every traffic state.
4. Set size and line-width scales.
5. Add several connection points when labels may sit on different sides.
6. Add a TMA override only when its display differs from the region.

## Validate

```text
python tools/color_profiles_manifest.py --validate-only
```

- Confirm every assigned symbol exists in `defined_symbols`.
- Confirm every `type` is `wireframe` or `filled`.
- Inspect every traffic state at several zoom levels.
- Drag labels around each symbol and check connection points.
- Confirm trails remain readable without dominating the target.

## Common mistakes

- Treating a scale as a percentage (`75`) instead of a decimal (`0.75`).
- Misspelling a symbol name in a state key.
- Leaving a wireframe path open when the source symbol is closed.
- Defining only one label connection point for an asymmetric symbol.
- Adding `height` and deleting `symbol_size`, which breaks older game versions.

Next: [[Colours]] or [[Misc Drawings]]. Finish with [[Validate and Submit]].