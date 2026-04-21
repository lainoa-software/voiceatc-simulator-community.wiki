This file details the use of constraints, and can be used to add constraints to an airport where they are incorrect, or you will like you need to override them. This file should be named `constraints.json`. 

The file should be formatted as follows:

`airport` - String - The concerned airport.

`airac_main` - Number - AIRAC for the constraints.

`stars` - Object - Contains the following information:
* `name of the STAR` - Object - Contains the following information:
  * `fix for the restriction` - Object - Contains the following information:
    * `altitude` - Object - Contains the following information:
      * `type` - String - Type of restriction. Can be `at`, `at_or_above`, `at_or_below` or `between`.
      * `ft` - Number - Which altitude it should be. NOT used when `type` is `between`.
      * `min_ft` - Number - Lowest altitude. Used when `type` is `between`.
      * `max_ft` - Number - Highest altitude. Used when `type` is `between`.

```json
{
  "airport": "RCTP",
  "airac_min": 2604,
  "stars": {
    "GRAC1A": {
      "GRACE": {
        "altitude": {
          "type": "at",
          "ft": 20000
        }
      }
    },
    "GRAC1B": {
      "GRACE": {
        "altitude": {
          "type": "at",
          "ft": 14000
        }
      }
    },
    "DRAK1A": {
      "DRAKE": {
        "altitude": {
          "type": "at_or_above",
          "ft": 20000
        }
      }
    },
    "DRAK1B": {
      "DRAKE": {
        "altitude": {
          "type": "between",
          "max_ft": 14000,
          "min_ft": 11000
        }
      }
    }
  }
}
```