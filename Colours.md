This file contains all the colour settings for the whole region, *or* a specific TMA/airport. This depends on the location of the file. It can either be placed in the "region folder", or in the "TMA folder", depending on what you want it to do. Colours in the "TMA folder" will override colours in the "region folder". The file should be named `colors.json`.

The file should be formatted as follows:

`forecast_tfc_color` - String - Hex colour of the traffic that will be entering your airspace.

`forecast_cs_color` - String - Hex colour for the callsign of traffic that will be entering your airspace.

`incoming_tfc_color` - String - Hex colour of traffic that is on inbound transfer to your sector.

`incoming_cs_color` - String - Hex colour of the callsign of traffic that is on inbound transfer to your sector.

`assumed_tfc_color` - String - Hex colour of traffic that is assumed by your sector.

`assumed_cs_color` - String - Hex colour of the callsign of traffic that is assumed by your sector.

`of_interest_tfc_color` - String - Hex colour of traffic that is of intrest to you.

`of_interest_cs_color` - String - Hex colour of the callsign of traffic that is of intrest to you.

`selected_tfc_color` - String - Hex colour of traffic that you have selected.

`selected_cs_color` - String - Hex colour of the callsign of traffic that you have selected.

`dragging_tfc_color` - String - Hex colour of traffic that you are dragging.

`dragging_cs_color` - String - Hex colour of the callsign of traffic that you are dragging.

`alien_tfc_color` - String - Hex colour of traffic not concerning your sector.

`alien_cs_color` - String - Hex colour of the callsign of traffic not concerning your sector.

`released_tfc_color` - String - Hex colour of traffic that is released.

`released_cs_color` - String - Hex colour of the callsign of traffic that is released.

***

`wake_light_color` - String - Hex colour of wake category if light.

`wake_medium_color` - String - Hex colour of wake category if medium.

`wake_heavy_color` - String - Hex colour of wake category if heavy.

`wake_super_color` - String - Hex colour of wake category if super.

***

`geo_color` - String - Hex colour of all country borders, lakes etc.

`sid_color` - String - Hex colour of SIDs drawn on the radar.

`star_color` - String - Hex colour of STARs drawn on the radar.

`tran_color` - String - Hex colour of transitions drawn on the radar.

`fix_color` - String - Hex colour of all fixes.

`vor_color` - String - Hex colour of all VORs.

`rwy_color` - String - Hex colour of all runways.

`ils_color` - String - Hex colour of extended centrelines.

***

`qdm_color` - String - Hex colour of drawn QDMs.

`route_tab_color` - String - Hex colour of the routes shown by pressing TAB.

`mrva_color` - String - Hex colour of MRVAs.

`alert_color` - String - Hex colour of traffic on STCA (Short term collision alert).

`bg_color` - String - Hex colour of the background.


***

```json
{
  "forecast_tfc_color": "a5a5a7",
  "forecast_cs_color": "a5a5a7",
  "incoming_tfc_color": "a5a5a7",
  "incoming_cs_color": "234813",
  "assumed_tfc_color": "a5a5a7",
  "assumed_cs_color": "a5a5a7",
  "of_interest_tfc_color": "a5a5a7",
  "of_interest_cs_color": "a5a5a7",
  "selected_tfc_color": "ffffff",
  "selected_cs_color": "ffffff",
  "dragging_tfc_color": "ffffff",
  "dragging_cs_color": "ffffff",
  "alien_tfc_color": "a5a5a7",
  "alien_cs_color": "a5a5a7",
  "released_tfc_color": "a5a5a7",
  "released_cs_color": "a5a5a7"
  "geo_color": "004a00",
  "sid_color": "005200",
  "star_color": "005200",
  "tran_color": "005200",
  "fix_color": "005200",
  "vor_color": "005200",
  "rwy_color": "5e8a55",
  "ils_color": "005200",
  "qdm_color": "ffff00",
  "route_tab_color": "ffff00",
  "mrva_color": "2f780c",
  "alert_color": "ff0000",
  "bg_color": "071010",
  "wake_light_color": "6B6E6B",
  "wake_medium_color": "3BF451",
  "wake_heavy_color": "F0E12A",
  "wake_super_color": "C00000",
}
```