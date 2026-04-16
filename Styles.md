This file contains all the style settings for the whole region, or a specific TMA/airport. This depends on the location of the file. It can either be placed in the "region folder", or in the "TMA folder", depending on what you want it to do. Styles in the "TMA folder" will override styles in the "region folder". The file should be named `style.json`.

The file should be formatted as follows:

`symbol_size` - Number - Size of the radar positioning symbol (RPS) as a precentage in decimals. 0.5 means 50% and 2 means 200% etc.

`traildot_size` - Number - Size of the expolated track symbols (the trail) as a precentage in decimals. 0.5 means 50% and 2 means 200% etc.

`symbol_line_width` - Number - The width of the lines in the symbols as a precentage in decimals. 0.5 means 50% and 2 means 200% etc.

`forecast_symbol` - String - Symbol of aircraft that will enter your airspace. Should be one of the defined symbols below.

`incoming_symbol` - String - Symbol of aircraft that is on inbound transfer. Should be one of the defined symbols below.

`assumed_symbol` - String - Symbol of aircraft that is assumed by your sector. Should be one of the defined symbols below.

`of_interest_symbol` - String - Symbol of aircraft that is of interest to your sector. Should be one of the defined symbols below.

`alien_symbol` - String - Symbol of aircraft that are uncorrelated. Should be one of the defined symbols below.

`released_symbol` - String - Symbol of aircraft that are released. Should be one of the defined symbols below.

`traildot_symbol` - String - Symbol of aircraft's trails (expolated track symbols). Should be one of the defined symbols below.

`defined_symbols` - Array of arrays - Defines all the symbols. Contains the following information:
* `The name` - Array -  The name of the symbol. Contains the following information:
    * `type` - String - Type of symbol. Either `wireframe` or `filled`.
    * `draw` - String - How to draw the symbol. This utilizes a coordinate system. M stands for `move to` and L for `line to`. 
    * `connection_points` - Array of arrays - Points where it will connect label to symbol. Each coordinate is in a separate array. Where there are multiple ones, it will select the best one.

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