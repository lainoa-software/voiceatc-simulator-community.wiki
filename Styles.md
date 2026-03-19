This file contains all the style settings for the whole region, or a specific TMA/airport. This depends on the location of the file. It can either be placed in the "region folder", or in the "TMA folder", depending on what you want it to do. Styles in the "TMA folder" will override styles in the "region folder". The file should be named `style.json`.

The file should be formatted as follows:

`defined_symbols` - Object - Each line here represents one symbol styling. The key is the name of the symbol. The value is a string containing a 13*13 grid of 1s or 0s. 1 represents a filled pixel, and 0 represents an empty pixel.

`forecast_symbol` - String - Symbol of aircraft that will enter your airspace. Should be one of the defined symbols above.

`incoming_symbol` - String - Symbol of aircraft that is on inbound transfer. Should be one of the defined symbols above.

`assumed_symbol` - String - Symbol of aircraft that is assumed by your sector. Should be one of the defined symbols above.

`of_interest_symbol` - String - Symbol of aircraft that is of interest to your sector. Should be one of the defined symbols above.

`unreleted_symbol` - String - Symbol of aircraft that are uncorrelated. Should be one of the defined symbols above.

`past_symbol` - String - Symbol of aircraft's trails (expolated track symbols). Should be one of the defined symbols above.

```json
{
  "defined_symbols": {
    "diamond": "0000001000000;0000010100000;0000100010000;0001000001000;0010000000100;0100000000010;1000000000001;0100000000010;0010000000100;0001000001000;0000100010000;0000010100000;0000001000000",
    "diamond_crossed": "0000001000000;0000011100000;0000101010000;0001001001000;0010001000100;0100001000010;1111111111111;0100001000010;0010001000100;0001001001000;0000101010000;0000011100000;0000001000000",
    "square": "1111111111111;1000000000001;1000000000001;1000000000001;1000000000001;1000000000001;1000000000001;1000000000001;1000000000001;1000000000001;1000000000001;1000000000001;1111111111111",
    "square_crossed": "1111111111111;1000001000001;1000001000001;1000001000001;1000001000001;1000001000001;1111111111111;1000001000001;1000001000001;1000001000001;1000001000001;1000001000001;1111111111111"
  },
  "forecast_symbol": "square_crossed",
  "incoming_symbol": "square_crossed",
  "assumed_symbol": "diamond_crossed",
  "of_interest_symbol": "square_crossed",
  "unrelated_symbol": "square_crossed",
  "past_symbol": "square_crossed"
}
```