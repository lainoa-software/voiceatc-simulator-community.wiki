This file contains information regarding different ATC configurations, so basically which controllers cover what with certain splits. This data is also almost impossible to gather online, and relies on you having real world information from somewhere. The file should be named `sector_configs.json`.

The file should be formatted as follows:

`sector_configs` - Array of objects - Contains the following information:
* `sector_config_id` - String - Id or name of the configuration.
* `runway_configs` - Array - Runway configurations of where this configuration should be used.
* `sectors` - Array of objects - Contains the following information:
    * `sector_ids` - Array or string - Sectors to be used. Must strictly be the names of those defined in `sector_definitions.json`
    * `frequency` - String - Frequency to be used for that grouping.

```json
{
  "sector_configs": [
    {
      "sector_config_id": "1",
      "runway_configs": ["1", "2", "3"],
      "sectors": [
        {
          "sector_ids": ["E", "W", "S"],
          "frequency": "126.655"
        }
      ]
    },
    {
      "sector_config_id": "2",
      "runway_configs": ["1", "2", "3"],
      "sectors": [
        {
          "sector_ids": "E",
          "frequency": "126.655"
        },
        {
          "sector_ids": ["W", "S"],
          "frequency": "123.755"
        }
      ]
    }
  ]
}
```