This file contains data regarding the MVA (Minimum Vectoring Altitude). Should be named `mva.json`. Data can often be found in the country's AIP. 

The file should be formatted as follows:

`airport` - String - Airport for the MVA.

`mva_areas` - Array of objects - Contains the following information:
* `area_id` - String - Name/id for the MVA sector.
* `minimum_altitude_ft`- Number - The MVA in feet.
* `polygon` - Array - Contains the coordinates for the MVA sector. Should be in decimal format.
* `labels` - Object - Contains the following information:
    * `text` - String - The text to display.
    * `position` - Array - Contains the coordinate for the text. Should be in decimal format.

```json
{
  "airport": "LEPA",
  "mva_areas": [
    {
      "area_id": "LECP3",
      "minimum_altitude_ft": 3200,
      "polygon": [
        [40.09063889, 4.14497222],
        [40.07008333, 4.06958333],
        [40.01175, 3.98163889],
        [39.92002778, 4.02852778],
        [39.88497222, 4.14561111],
        [39.90869444, 4.16480556],
        [39.92111111, 4.19472222],
        [39.92205556, 4.22302778],
        [40.01986111, 4.23338889],
        [40.09063889, 4.14497222]
      ],
      "labels": [
        {
          "text": "3200",
          "position": [40.00672226, 4.08796625]
        }
      ]
    },
    {
      "area_id": "LECP4",
      "minimum_altitude_ft": 2700,
      "polygon": [
        [40.09616667, 4.25108333],
        [40.20013889, 4.24391667],
        [40.19958333, 4.17408333],
        [40.19172222, 4.11197222],
        [40.16158333, 4.00888889],
        [40.11472222, 3.92227778],
        [40.06933333, 3.86805556],
        [40.05583333, 3.85194444],
        [39.97841667, 3.80455556],
        [39.77041667, 4.16891667],
        [39.88825, 4.43025],
        [40.09616667, 4.25108333]
      ],
      "labels": [
        {
          "text": "2700",
          "position": [39.99478347, 3.90619976]
        }
      ]
    }
  ]
}
```