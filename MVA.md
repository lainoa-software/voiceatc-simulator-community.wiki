This file contains data regarding the MVA (Minimum Vectoring Altitude). Should be named `mva.json`. Data can often be found in the country's AIP. 

The file should be formatted as follows:

`airport` - String - Airport for the MVA.

`mva_areas` - Array of objects - Contains the following information:
* `area_id` - String - Name/id for the MVA sector.
* `minimum_altitude_ft`- Number - The MVA in feet.
* `polygon` - Array - Contains the coordinates for the MVA sector. Should be in decimal format.
* `labels` - Object- Contains the following information:
    * `text` - String - The text to display.
    * `position` - Array - Contains the coordinate for the text. Should be in decimal format.