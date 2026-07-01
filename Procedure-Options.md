This file contains data regarding which STARs and SIDs to use for different runways. Should be named `procedure_options.json`. Sadly, this data isn't really obtainable in any other way than observing for example FlightRadar24, or knowing your airport's procedures.

The *SID/STAR/TRANS identifier* is the abbreviated name of the procedure. E.g. *NILU2M* and *PETE2G* for NILUG2M and PETEV2G respectively.

The file should be formatted as follows:

`airport` - String - Airport that it applies to.

`schema_version` - Number - Used for internal purposes. Should for now always be `1`.

`airac_min` - Number - Which AIRAC the file should apply after. If set to 2604, it will apply to AIRAC 2604 and all after that.

`defaults` - Object - Contains the following information:
* `spawn_enabled` - Boolean - This is what the game will default to if nothing is mentioned for a procedure. If this is set to `false` and later on you don't define anything for a certain SID - then it will revert to default -> false. This can be used to keep the file shorter and to aviod repetition. 

`stars` - Object - Contains the following information:
* `(STAR identifier)` - Object - Contains the following information:
    * `spawn_enabled` - Boolean - Wheather aircraft can spawn on this STAR or not.

`sids` - Object - Contains the following information:
* `(SID identifier)` - Object - Contains the following information:
    * `spawn_enabled` - Boolean - Wheather aircraft can spawn on this SID or not.

`iaps` - Object - Contains the following information:
* `(IAP identifier)` - Object - Contains the following information:
    * `spawn_enabled` - Boolean - Wheather aircraft can spawn on this IAP (initial approach procedure) or not.

`runways` - Object - Contains the following information:
* `(Runway number)` - Object - Contains the following information:
    * `stars` - Object - Contains the following information:
        * `(STAR identifier)` - Object - Contains the following information:
            * `spawn_enabled` - Boolean - Wheather aircraft can spawn on this STAR or not.
    * `sids` - Object - Contains the following information:
        * `(SID identifier)` - Object - Contains the following information:
            * `spawn_enabled` - Boolean - Wheather aircraft can spawn on this SID or not.
    * `iaps` - Object - Contains the following information:
        * `(IAP identifier)` - Object - Contains the following information:
            * `spawn_enabled` - Boolean - Wheather aircraft can spawn on this IAP or not.

`configs` - Object - Contains the following information:
* `(Config ID)` - Object - Contains the following information:
    * `stars` - Object - Contains the following information:
        * `(STAR identifier)` - Object - Contains the following information:
            * `spawn_enabled` - Boolean - Wheather aircraft can spawn on this STAR or not.
    * `sids` - Object - Contains the following information:
        * `(SID identifier)` - Object - Contains the following information:
            * `spawn_enabled` - Boolean - Wheather aircraft can spawn on this SID or not.
    * `iaps` - Object - Contains the following information:
        * `(IAP identifier)` - Object - Contains the following information:
            * `spawn_enabled` - Boolean - Wheather aircraft can spawn on this IAP or not.

```json
{
  "airport": "EDDF",
  "schema_version": 1,
  "airac_min": 2606,
  "defaults": { "spawn_enabled": false },
  "stars": {},
  "sids": {},
  "iaps": {},
  "runways": {
    "25C": {
      "sids": {
        "MARU3W": { "spawn_enabled": true },
        "OBOK3W": { "spawn_enabled": true },
        "TOBA3W": { "spawn_enabled": true }
      }
    },
    "07C": {
      "sids": {
        "MARU6E": { "spawn_enabled": true },
        "OBOK2E": { "spawn_enabled": true },
        "TOBA2D": { "spawn_enabled": true }
      }
    },
    "18": {
      "sids": {
        "ANEK2L": { "spawn_enabled": true },
        "CIND8S": { "spawn_enabled": true },
        "SOBR2L": { "spawn_enabled": true }
      }
    }
  },
  "configs": {
    "25": {
      "sids": {
        "SULU4D": { "spawn_enabled": true }
      },
      "stars": {
        "DIXA1A": { "spawn_enabled": true },
        "IMCO1A": { "spawn_enabled": true },
        "DEBH1B": { "spawn_enabled": true },
        "EMPA5B": { "spawn_enabled": true },
        "KERA5A": { "spawn_enabled": true },
        "RASV1A": { "spawn_enabled": true },
        "ROLI5A": { "spawn_enabled": true }
      }
    },
    "07": {
      "sids": {
        "SULU7S": { "spawn_enabled": true }
      },
      "stars": {
        "DIXA1D": { "spawn_enabled": true },
        "IMCO1D": { "spawn_enabled": true },
        "DEBH1C": { "spawn_enabled": true },
        "EMPA5C": { "spawn_enabled": true },
        "KERA5D": { "spawn_enabled": true },
        "RASV1D": { "spawn_enabled": true },
        "ROLI5D": { "spawn_enabled": true }
      }
    }
  }
}
```