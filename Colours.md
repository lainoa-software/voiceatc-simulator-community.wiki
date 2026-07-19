# Create a radar colour profile

![Level: Core](https://img.shields.io/badge/level-core-blue)

Create `colors.json` in a [[Region]] or [[TMA]] folder to match a real radar
display. A TMA profile overrides the regional profile.

## Prerequisites

- Choose the scope before editing colors.
- Obtain a reliable display reference.
- Keep enough contrast for traffic, alerts, and the background.

Use six-digit hexadecimal strings without `#`.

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

## Example

```json
{
  "bg_color": "343a3e",
  "controlled_sector_color": "ffffaa",

  "assumed_tfc_color": "e3e3e3",
  "incoming_tfc_color": "9cd595",
  "selected_tfc_color": "e3e3e3",
  "dragging_tfc_color": "e3e3e3",
  "alien_tfc_color": "858076",
  "alien_cs_color": "858076",
  "released_tfc_color": "b48b5a",
  "released_cs_color": "b48b5a",

  "wake_light_color": "e3e3e3",
  "wake_medium_color": "e3e3e3",
  "wake_heavy_color": "ffffff",
  "wake_super_color": "ffffff",

  "geo_color": "2c2c2c",
  "sid_color": "646c6f",
  "star_color": "646c6f",
  "tran_color": "646c6f",
  "fix_color": "9f9fa0",
  "vor_color": "9f9fa0",
  "rwy_color": "52be73",
  "ils_color": "52be73",

  "qdm_color": "d7bea3",
  "route_tab_color": "29f529",
  "mrva_color": "9f9fa0",
  "alert_color": "e11920"
}

```

## Steps

1. Copy a complete profile from a similar region.
2. Set the background and map colors first.
3. Set traffic states and callsign colors.
4. Make alerts unmistakable.
5. Adjust wake and procedure colors.
6. Add a TMA override only for values that must differ locally.

## Validate

- Parse the file as JSON.
- Confirm every color is six hexadecimal characters.
- Inspect forecast, incoming, assumed, selected, alien, and released traffic.
- Open map, procedure, MVA, route-preview, and ILS layers.
- Trigger or use a test case for the alert color.

## Common mistakes

- Including `#` in a profile value.
- Setting a target color but forgetting its callsign counterpart.
- Giving assumed traffic too little contrast against the background.
- Copying a TMA override to region level and changing unrelated airports.

Next: [[Styles]].