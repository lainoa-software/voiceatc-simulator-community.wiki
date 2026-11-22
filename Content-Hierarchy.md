# Where repository files belong

This is the layout of your community repository clone. For the separate game installation
paths, use [[Test Locally]]. You only need the folders and files your contribution uses.

## Content hierarchy

```text
Region / [Nationality] / FIR-or-ARTCC / [ACC group] / Terminal / [Airport]
```

Bracketed layers are optional; there may be at most one ACC group. Continental US paths
omit nationality. Elsewhere, reuse the registered hierarchy, including its nationality
layer where present. Region and nationality come from the FIR identifier, not a continent name.

| Example | Repository terminal path |
|---|---|
| Amsterdam | `E/EH/EHAA/AMSTERDAM_TMA` |
| Stockholm | `E/ES/ESAA/ESOS_Y/ESOS_APP` |
| Chicago O'Hare | `K/KZAU/CHICAGO_ORD_TMA` |

Append the airport ICAO for airport-specific files. Confirm new assignments against official
sources and the repository registry; do not infer ownership merely from a nearby airport.

## File placement

| Files | Repository location |
|---|---|
| `runway_configs.json`, `procedure_options.json`, `constraints.json`, `map_display.json` | Airport folder |
| `visual_procedures.json`, `visual_go_arounds.json`, `visual_sight_references.json` | Airport folder; related files share procedure/variant IDs |
| `mva.json`, `misc_drawings.json` | Terminal folder |
| `sector_definitions.json`, `tma_structure.json` | Terminal folder, together; see [[TMA Structure]] |
| `tma_coordination.json` | Terminal folder, beside them; see [[TMA Coordination]] |
| `acc_structure.json`, `acc_coordination.json` | FIR/ARTCC folder, read by every terminal area beneath it; see [[ACC Structure]] and [[ACC Coordination]] |
| `colors.json`, `style.json` | Region, nationality, FIR/ARTCC, ACC or terminal scope |
| Player route | Website-managed `ROUTES/player/`; see [[Routes]] |

## Register a new terminal area or airport

Registration validates the proposed repository structure; it is not needed for a local
airport drop-in. Create your source folders first, then follow
[[Validate and Submit#register-a-new-terminal-area-or-airport]].

The [hierarchy authority](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/CONTENT_HIERARCHY.md)
owns the exact rules and registry. In particular, do not invent placeholder FIRs such as
`KXXX` or `EDXX`. US release aliases `K/KA` through `K/KZ` are generated distribution
paths, not source folders to create.

## Reference by level

[[Region]] → [[FIR]] → optional [[ACC]] → [[TMA]] → [[Airport]].
From the clone root, check placement with:

```powershell
python tools/content_hierarchy.py --validate-only
```

A passing result checks the structure. Each data type still needs its own validator and
game check in [[Validate and Submit]].
