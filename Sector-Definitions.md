This file contains all the coordinates for all ATC sectors. Data can often be found in the contry's AIP, but to always sadly. The file should be named `sector_definitions.json`.

The file should be formatted as follows:

`sector_definitions` - Array of objects - Contains the following information:
* `sector_id` - String - ID or name of the sector.
* `lower_limit` - Number - The lower limit of the sector.
* `higher_limit` - Number - The higher limit of the sector.
* `polygon` - Array of arrays - Contains all the coordinates for the sector. Should be in decimal format.

```json
{
  "sector_definitions": [
    {
      "sector_id": "E",
      "lower_limit": 2000,
      "higher_limit": 19500,
      "polygon": [
        [60.022777777778, 18.740277777778],
        [59.882777777778, 18.846944444444],
        [59.682777777778, 18.996388888889],
        [59.538888888889, 18.836111111111],
        [59.213333333333, 18.479722222222],
        [59.347777777778, 17.964166666667],
        [59.404444444444, 17.852222222222],
        [59.65, 17.936666666667],
        [59.890555555556, 18.025833333333],
        [60.022777777778, 18.740277777778]
      ]
    },
    {
      "sector_id": "E",
      "lower_limit": 6500,
      "higher_limit": 19500,
      "polygon": [
        [59.404444444444, 17.852222222222],
        [59.347777777778, 17.964166666667],
        [59.213333333333, 18.479722222222],
        [59.013055555556, 18.136666666667],
        [59.249444444444, 17.797777777778],
        [59.404444444444, 17.852222222222]
      ]
    },
    {
      "sector_id": "S",
      "lower_limit": 2000,
      "higher_limit": 6500,
      "polygon": [
        [59.404444444444, 17.852222222222],
        [59.347777777778, 17.964166666667],
        [59.213333333333, 18.479722222222],
        [59.013055555556, 18.136666666667],
        [59.249444444444, 17.797777777778],
        [59.404444444444, 17.852222222222]
      ]
    },
    {
      "sector_id": "S",
      "lower_limit": 2000,
      "higher_limit": 10500,
      "polygon": [
        [59.249444444444, 17.746666666667],
        [59.249444444444, 17.797777777778],
        [59.013055555556, 18.136666666667],
        [58.616388888889, 17.456944444444],
        [58.966111111111, 17.407777777778],
        [58.975833333333, 17.26],
        [58.975833333333, 17.26],
        [59.0125, 16.711111111111],
        [59.161944444444, 16.789444444444],
        [59.283888888889, 16.858611111111],
        [59.283888888889, 16.858611111111],
        [59.249444444444, 17.746666666667]
      ]
    }
  ]
}
```