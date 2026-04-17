This files containes all data regarding miscellaneous drawings on the radar, that serve no purpose except for giving a realistic feel. The file should be named `misc_drawings.json`. Finding data for this file is next to impossible, but if you have real world reference pictures, it's completely doable. 

The file should be formatted as follows:

`airports` - Array - All airports relevant for the file.

`runway_config` - String - Which runway configuration should it display for.

`line_selections` - Array of objects - Contains the following information:
* `color`  - String - Either a hex code for the colour, or a set name, such as `STAR`, `SID` etc.
* `dash_length` - Number - If having a dashed line, then this is the lenght of the dashes.
* `gap_length` - Number - If having a dashed line, then this the lenght of the gaps.
* `points` - Array of arrays - Contains all the coordinates in decimal format. Each coordinate should be in a separate array.

`filled_polygons` - Array of objects - Instead of lines, these are filled polygons. Contains the following information:
* `points` - Array of arrays - Contains all the coordinates in decimal format. Each coordinate should be in a separate array.
* `color` - String - Colour of the polygon.

`labels` - Array of objects - Labels, or free text, to be placed on the radar screen.
* `text` - String - The text itself.
* `color`  - String - Either a hex code for the colour, or a set name, such as `STAR`, `SID` etc.
* `point` - Array - The coordinate for the label.

```json
{
  "airports": ["LEMD"],
  "runway_config": "NORTH",
  "line_sections": [
    {
      "color": "STAR",
      "points": [
        [40.11138888888889, -3.538611111111111],
        [40.1175, -3.5458333333333334],
        [40.12416666666667, -3.551944444444444],
        [40.13111111111111, -3.557222222222222],
        [40.13861111111111, -3.5616666666666665],
        [40.146388888888886, -3.565],
        [40.154444444444444, -3.5675],
        [40.1625, -3.5688888888888886],
        [40.170833333333334, -3.5691666666666664],
        [40.178888888888885, -3.5686111111111107],
        [40.18694444444444, -3.5666666666666664],
        [40.19499999999999, -3.5638888888888887]
      ]
    },
    {
      "color": "#244985",
      "dash_length": 1.0,
      "gap_length": 0.3,
      "points": [
        [40.27722222222222, -3.333055555555555],
        [40.2825, -3.3255555555555554],
        [40.28861111111111, -3.3191666666666664],
        [40.29555555555555, -3.3141666666666665],
        [40.30277777777778, -3.3105555555555553],
        [40.31055555555555, -3.308333333333333],
        [40.318333333333335, -3.3080555555555553],
        [40.32611111111112, -3.3091666666666666],
        [40.33388888888889, -3.3119444444444444],
        [40.340833333333336, -3.316111111111111],
        [40.347500000000004, -3.3216666666666663]
      ]
    }
  ],
  "filled_polygons": [
    {
      "color": "#1E1E1E",
      "points": [
        [25.916666666667, 55.634722222222],
        [25.466666666667, 55.75],
        [25.383333333333, 56.166666666667],
        [24.783888888889, 55.098888888889],
        [24.883888888889, 54.899444444444],
        [25.916666666667, 55.634722222222]
      ]
    }
  ],
  "labels": [
    "text": "Max 2500 feet",
    "color": "#244985",
    "point": [40.146388888888886, -3.565]
  ]
}

```