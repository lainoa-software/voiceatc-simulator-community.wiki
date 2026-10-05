# Create radar symbols and sizing

Create `style.json` in a [[Region]] or [[TMA]] folder to define target symbols,
trail dots, line widths, and label connection points. TMA values override the
regional style.

## Prerequisites

- Obtain a reliable display reference.
- Define the matching [[Colours]] profile.
- Understand the local symbol coordinate system.

## Where the files go

Put `style.json` at the appropriate repository profile scope (region through terminal).
Example: `L/LE/style.json`.
Test under `community\color_profiles\<scope>\`, with `colors.json` and a scope-local override flag. See [[Test Locally#colours-styles-and-skin-previews]].

## Example

This complete style demonstrates the symbol definitions below. Test it beside a working `colors.json`; it is an authoring example, not a new claim about a real facility.

[Source example](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/L/LE/style.json)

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
      "connection_points": [
        [0, 0]
      ]
    },
    "square_crossed": {
      "type": "wireframe",
      "draw": "M -7 0 L 7 0 M 0 -7 L 0 7 M 7 7 L 7 -7 L -7 -7 L -7 7 L 7 7",
      "connection_points": [
        [0, 0]
      ]
    },
    "diamond_filled": {
      "type": "filled",
      "draw": "M 0 -7 L 7 0 L 0 7 L -7 0",
      "connection_points": [
        [0, 0]
      ]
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

## Test locally

Follow [[Test Locally]] for installation and cleanup. Inspect every traffic state at several zoom levels, drag labels around symbols and check trail-dot size. This changes radar symbols; interface panels belong to Skins.

## Validate

From the community clone root:

```powershell
python tools/color_profiles_manifest.py --validate-only
```

- Confirm every assigned symbol exists in `defined_symbols`.
- Confirm every `type` is `wireframe` or `filled`.
- Inspect every traffic state at several zoom levels.
- Drag labels around each symbol and check connection points.
- Confirm trails remain readable without dominating the target.

A successful check reports validated content. If it fails, fix the named file/field; see [[Troubleshooting]].

## Submit

Follow [[Validate and Submit]]. Include the source evidence and what you checked in-game. Do not commit local test flags or generated manifests.

## Sizing keys

| Key | Type | Purpose |
|---|---|---|
| `symbol_size` | number | Target-symbol scale; `1.0` is 100% |
| `traildot_px` | number | Trail-dot size in whole screen pixels; `3` is the default |
| `traildot_size` | number | Legacy trail-symbol scale, still supported (see below) |
| `symbol_line_width` | number | Wireframe line-width scale |

### Trail-dot size

Trail dots are sized in **whole screen pixels**, the way real radar displays
size their history marks, so `traildot_px` means exactly what it says and does
not shift if the label font changes. Write a plain integer: `3` is the shipped
default, `4` is a chunkier dot.

`traildot_size` is the older key and remains supported. It was a fraction
of the callsign-row height, so the game converts it to pixels on load and your
dots keep the size you tuned — you do not need to change anything.

> **Do not publish `traildot_px` yet.** A game version that predates the key
> rejects the *whole* profile when it sees one, losing your colours and labels
> too. Keep publishing `traildot_size` until the maintainers confirm the
> minimum supported version understands `traildot_px`.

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

For a trail-dot symbol, a `height` here still wins over `traildot_px`.

Partial example: this member belongs inside `defined_symbols`.

```text
"diamond_crossed": {
  "type": "wireframe",
  "draw": "M 0 -7 L 7 0 L 0 7 L -7 0 L 0 -7",
  "height": 1.0,
  "connection_points": [[0, 0]]
}
```

## Common mistakes

- Treating a scale as a percentage (`75`) instead of a decimal (`0.75`).
- Misspelling a symbol name in a state key.
- Leaving a wireframe path open when the source symbol is closed.
- Defining only one label connection point for an asymmetric symbol.
- Adding `height` and deleting `symbol_size`, which breaks older game versions.

Return to [[Home]] or [[Test Locally]].
