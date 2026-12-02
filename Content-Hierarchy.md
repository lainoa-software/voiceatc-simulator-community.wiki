# Where repository files belong

This is the layout of your community repository clone. For the separate game installation paths, use [[Test Locally]]. You only need the folders and files your contribution uses.

## Content hierarchy

```text
Region / [Nationality] / FIR-or-ARTCC / [Unit container] / Terminal / [Airport]
```

Bracketed layers are optional; there may be at most one unit container (`ACC`) folder matching a unit ID declared in the FIR's `acc_definitions.json`. Continental US paths omit nationality. Elsewhere, reuse the registered hierarchy, including its nationality layer where present.

| Example | Repository terminal path |
|---|---|
| Amsterdam | `E/EH/EHAA/AMSTERDAM_TMA` |
| Palma (owned by `LECP` unit) | `L/LE/LECB/LECP/PALMA_TMA` |
| Valencia (owned by `LECL` unit) | `L/LE/LECB/LECL/VALENCIA_TMA` |
| Chicago O'Hare | `K/KZAU/CHICAGO_ORD_TMA` |

Append the airport ICAO for airport-specific files. Confirm new assignments against official sources and the repository registry; do not infer ownership merely from a nearby airport.

## File placement

| Files | Repository location |
|---|---|
| `runway_configs.json`, `procedure_use.json`, `initial_climb.json`, `departure_variants.json`, `constraints.json`, `visual_approaches.json` | Airport folder |
| `map_display.json` | FIR/ARTCC, terminal, or airport folder (`positions` overrides keyed by position `call_sign`) |
| `mva.json`, `misc_drawings.json` | Terminal or airport folder |
| `sector_definitions.json`, `tma_definitions.json`, `tma_layout.json` | Terminal folder, together; see [[TMA Definitions]] and [[TMA Layout]] |
| `tma_coordination.json` | Terminal folder, beside them (optional); see [[TMA Coordination]] |
| `acc_definitions.json`, `acc_layout.json`, `acc_coordination.json` | FIR/ARTCC folder, read by every terminal area beneath it; see [[ACC Definitions]], [[ACC Layout]], and [[ACC Coordination]] |
| `colors.json`, `style.json` | Region, nationality, FIR/ARTCC, unit container, or terminal scope |
| Player route | Website-managed `ROUTES/player/`; see [[Routes]] |

## Validate placement

The [hierarchy authority](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/CONTENT_HIERARCHY.md) owns the exact rules and registry. From the clone root, check placement with:

```powershell
python tools/content_hierarchy.py --validate-only
```

Return to [[Home]] or [[Test Locally]].
