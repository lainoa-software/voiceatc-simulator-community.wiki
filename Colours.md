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

`controlled_sector_color` - String - Hex colouf of the airspace controlled by you.


***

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