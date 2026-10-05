# Create a radar colour profile

Create `colors.json` in a [[Region]] or [[TMA]] folder to match a real radar
display. A TMA profile overrides the regional profile.

## Prerequisites

- Choose the scope before editing colors.
- Obtain a reliable display reference.
- Keep enough contrast for traffic, alerts, and the background.

Use six-digit RGB or eight-digit RGBA hexadecimal strings without `#`.

## Where the files go

Put `colors.json` at the appropriate repository profile scope (region through terminal).
Example: `L/LE/colors.json`.
Test under `community\color_profiles\<scope>\`, with `colors.json` and a scope-local override flag. See [[Test Locally#colours-styles-and-skin-previews]].

## Example

[Source example](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/L/LE/colors.json)

```json
{
  "bg_color": "080808",
  "assumed_tfc_color": "0bb14C",
  "incoming_tfc_color": "B3dc91",
  "selected_tfc_color": "f7ee2d",
  "dragging_tfc_color": "f79621",
  "alien_tfc_color": "888b90",
  "alien_cs_color": "888b90",
  "released_tfc_color": "85858e",
  "released_cs_color": "85858e",
  "wake_light_color": "6b6e6b",
  "wake_medium_color": "3bf451",
  "wake_heavy_color": "f0e12a",
  "wake_super_color": "c00000",
  "geo_color": "3c3c3c",
  "sid_color": "7c7c7c",
  "star_color": "7c7c7c",
  "tran_color": "7c7c7c",
  "fix_color": "7c7c7c",
  "vor_color": "7c7c7c",
  "rwy_color": "787878",
  "ils_color": "969696",
  "qdm_color": "ff7d41",
  "route_tab_color": "ff7d41",
  "mrva_color": "664c00",
  "alert_color": "ff0000"
}
```

## Steps

1. Copy a complete profile from a similar region.
2. Set the background and map colors first.
3. Set traffic states and callsign colors.
4. Make alerts unmistakable.
5. Adjust wake and procedure colors.
6. Create a TMA profile only where the display differs. Start from a working complete profile.

## Test locally

Follow [[Test Locally]] for installation and cleanup. Inspect traffic and callsign states, map layers and alerts against the background. Test the intended airport and another scope to detect unintended changes.

## Validate

From the community clone root:

```powershell
python tools/color_profiles_manifest.py --validate-only
```

- Parse the file as JSON.
- Confirm every color is six or eight hexadecimal characters.
- Inspect forecast, incoming, assumed, selected, alien, and released traffic.
- Open map, procedure, MVA, route-preview, and ILS layers.
- Trigger or use a test case for the alert color.

A successful check reports validated content. If it fails, fix the named file/field; see [[Troubleshooting]].

## Submit

Follow [[Validate and Submit]]. Include the source evidence and what you checked in-game. Do not commit local test flags or generated manifests.

## Traffic colors

Traffic-symbol keys end in `_tfc_color`. Callsign keys end in `_cs_color`.

| State prefix | Meaning |
|---|---|
| `forecast` | Will enter the airspace |
| `incoming` | On inbound transfer |
| `assumed` | Assumed by the player's sector |
| `of_interest` | Relevant to the sector |
| `selected` | Selected by the player |
| `dragging` | Label currently being dragged |
| `alien` | Not controlled or relevant |
| `released` | Released from the sector |

For example, `incoming_tfc_color` sets the target symbol and
`incoming_cs_color` sets its callsign.

## Wake colors

- `wake_light_color`
- `wake_medium_color`
- `wake_heavy_color`
- `wake_super_color`

## Map and procedure colors

- `geo_color`, `sid_color`, `star_color`, `tran_color`
- `fix_color`, `vor_color`, `rwy_color`, `ils_color`
- `qdm_color`, `route_tab_color`, `mrva_color`
- `alert_color`, `bg_color`, `controlled_sector_color`

## Common mistakes

- Including `#` in a profile value.
- Setting a target color but forgetting its callsign counterpart.
- Giving assumed traffic too little contrast against the background.
- Copying a TMA override to region level and changing unrelated airports.

Return to [[Home]] or [[Test Locally]].
