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
        * `(SID identifier)` - Object - Contains the following information:
            * `spawn_enabled` - Boolean - Wheather aircraft can spawn on this SID or not.