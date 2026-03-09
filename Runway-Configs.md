This file contains information regarding different runway configurations to be used. Should be named `runway_configs.json`.

The file should be formatted as follows:

`airport` - Airport in question. Should be a string.

`runway_configs` - Array of objects. Contains the following information:
* `id` - String - Short name of the runway configuration.
* `name` - String - Longer name of runway configurations.
* `arr` - String - Arrival runway.
* `dep` - String - Departure runway.