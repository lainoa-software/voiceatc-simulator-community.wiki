This file contains information regarding different runway configurations to be used. Should be named `runway_configs.json`.

The file should be formatted as follows:

`airport` - String - Airport in question.

`runway_configs` - Object - Contains the following information:
* `id` - String - Short name of the runway configuration. Used when defining sectors and drawings.
* `name` - String - Longer name of runway configurations. Shown in-game when selecting the config.
* `arr` - String - Arrival runway.
* `dep` - String - Departure runway.

```json
{
  "airport": "LEPA",
  "runway_configs": [
    {
      "id": "WLR",
      "name": "PREFERENTIAL",
      "arr": "24L",
      "dep": "24R"
    },
    {
      "id": "ELR",
      "name": "NON PREFERENTIAL",
      "arr": "06L",
      "dep": "06R"
    }
  ]
}
```