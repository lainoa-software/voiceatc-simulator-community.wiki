# Airspace basics: units, positions, sectors and volumes

The sector files use a handful of words that sound alike. This page gives each one a short meaning, then shows all of them in one real example: the Palma TMA in Spain (`L/LE/LECB/LECP/PALMA_TMA`), as it sits in the repository today.

## The words

| Word | Short meaning | Palma example | File |
|---|---|---|---|
| **FIR** | The big region a country's airspace is split into. One folder. | `LECB`, Barcelona FIR | folder |
| **Centre (ACC)** | The en-route unit that works the FIR. | `LECB_CTR`, "Barcelona Control" | `acc_definitions.json` |
| **Sub-centre** | A part of a centre with its own name. It can hold terminal folders (a unit container). | `LECP_CTR`, "Palma TACC" | `acc_definitions.json` |
| **TMA** | A terminal area: a group of airports and the air around them. One folder. | `PALMA_TMA`: LEPA, LEIB, LEMH | folder |
| **Unit** | An ATC facility: a tower, an approach or a centre. It has a radio call sign and services. | `LEPAAPP` "Palma Control", `LEIBTWR` "Ibiza Tower" | `units[]` |
| **Position (seat)** | One controller seat inside a unit, with one frequency. The player sits in a seat. | `LECPIXX` on 118.125, unit `LEPAAPP` | `positions[]` |
| **Sector** | A named piece of airspace: an ID, a short name (up to 5 characters) and a title. It has no shape of its own. | `LECPIXX`, name `IXX` | `sector_definitions.json` `sectors` |
| **Volume** | One 3D block: a polygon plus a floor and a ceiling in feet. Each volume says which sector it belongs to. A sector's shape is all of its volumes together. | `LECPIXX` from 2,500 to 24,500 ft over Ibiza | `sector_definitions.json` `volumes[]` |
| **Zone** | A sector that is an airport's CTR or ATZ. | `LEIBCTR`, Ibiza CTR, 0 to 2,500 ft | `tma_definitions.json` `zones[]` |
| **Configuration** | Which seats are open and which sectors each one works at one time. | `1A`: one seat works everything. `8A`: eight seats. | `tma_layout.json` |

Two of these are easy to mix up.

- **Sector vs volume.** A sector is the name. Volumes are the blocks that give it its shape. Palma's file has 19 sectors and 170 volumes.
- **Position vs sector.** A position is a person on a frequency. A sector is air. They often share an ID (seat `LECPIXX` works sector `LECPIXX`), but a configuration can give one seat several sectors.

## How they nest

```text
L/LE/LECB/                          FIR folder
│  acc_definitions.json             Centre LECB_CTR, sub-centre LECP_CTR
│  sector_definitions.json          Centre sectors, e.g. LECPGXX, LECPTXX
│
└── LECP/                           Sub-centre folder (unit container)
    └── PALMA_TMA/                  TMA folder
        │  tma_definitions.json     Units, positions, zones
        │  sector_definitions.json  Sectors and their volumes
        │  tma_layout.json          Configurations
        ├── LEPA/                   Palma airport files
        ├── LEIB/                   Ibiza
        └── LEMH/                   Menorca
```

```text
Unit LEPAAPP "Palma Control"
 ├── Position LECPIXX  118.125  ──works──▶  Sector LECPIXX (IXX)  ──made of──▶  volumes
 ├── Position LECPAPR  119.155  ──works──▶  Sector LECPAPR (APR)  ──made of──▶  volumes
 └── ...
Unit LEIBTWR "Ibiza Tower"
 └── Position LEIBTWR  118.505  ──works──▶  Sector LEIBCTR (zone: Ibiza CTR)
```

## Volumes: one sector, several blocks

Air is rarely one simple box. Where a lower piece belongs to someone else, the sector above starts higher, so you draw it as a separate volume with a raised floor.

Side view over Ibiza (not to scale):

```text
 ft
24,500 ┌────────────────────────────────────────────┐
       │                                            │
       │            LECPIXX  (sector IXX)           │
       │                                            │
       │   volume A          volume B      volume A │
       │   0 – 24,500    2,500 – 24,500   0 – 24,500│
 2,500 │              ┌──────────────┐              │
       │              │   LEIBCTR    │              │
       │              │ 0 – 2,500 ft │              │
     0 └──────────────┴──────────────┴──────────────┘
                         Ibiza (LEIB)
```

In the file this is:

```json
{
  "sectors": {
    "LECPIXX": { "name": "IXX", "title": "IXX" },
    "LEIBCTR": { "name": "CTR", "title": "CTR IBIZA" }
  },
  "volumes": [
    { "sector_ids": ["LECPIXX"], "lower_limit": 0,    "higher_limit": 24500, "polygon": [ ... ] },
    { "sector_ids": ["LECPIXX"], "lower_limit": 0,    "higher_limit": 24500, "polygon": [ ... ] },
    { "sector_ids": ["LEIBCTR"], "lower_limit": 0,    "higher_limit": 2500,  "polygon": [ ... ] },
    { "sector_ids": ["LECPIXX"], "lower_limit": 2500, "higher_limit": 24500, "polygon": [ ... ] }
  ]
}
```

The real file has two 0 to 24,500 ft volumes for `LECPIXX`, drawn around the CTR (shown as "volume A"). The fourth volume follows the CTR's outline but starts at 2,500 ft, so IXX sits on top of the CTR. Every polygon closes on its first point.

Then `tma_definitions.json` says the CTR sector is Ibiza's zone. In `tma_layout.json` the seat `LEIBTWR` (Ibiza Tower) works it:

```json
"zones": [ { "sector": "LEIBCTR", "kind": "CTR", "airport": "LEIB" } ]
```

## Configurations: the same air, split differently

The air stays the same. A configuration only says how many seats are open and who works what. Palma Control (`LEPAAPP`) has six configurations in `tma_layout.json`. Three of them:

```text
1A  one seat                 8A  eight seats (runway 24)        3D  five seats
┌───────────────────────┐   ┌──────┬──────┬──────┬──────┐     ┌───────┬───────┬───────┐
│ LECPALP               │   │ APP  │ DWX  │ L1W  │ L2W  │     │ APR   │ MXX   │ IXX   │
│  works LECPALP,       │   ├──────┼──────┼──────┼──────┤     ├───────┼───────┴───────┤
│  LECPGXX, LECPTXX     │   │ MXX  │ IXX  │ IAE  │ IAW  │     │ IAE   │ IAW           │
└───────────────────────┘   └──────┴──────┴──────┴──────┘     └───────┴───────────────┘
```

```json
"configurations": {
  "LEPAAPP": {
    "3D": { "airports": ["LEPA", "LEIB", "LEMH"],
            "positions": { "LECPAPR": ["LECPAPR"], "LECPMXX": ["LECPMXX"], "LECPIXX": ["LECPIXX"],
                           "LECPIAE": ["LECPIAE"], "LECPIAW": ["LECPIAW"] } },
    "1A": { "airports": ["LEPA"],
            "positions": { "LECPALP": ["LECPALP", "LECPGXX", "LECPTXX"] } }
  }
}
```

In `1A` the one seat `LECPALP` works three sectors. `LECPGXX` and `LECPTXX` are centre sectors from the FIR's `sector_definitions.json`, which a TMA configuration can name too.

## Where to go next

- Draw the blocks: [[Sector Definitions]]
- Declare units, seats and zones: [[TMA Definitions]]
- Split the seats: [[TMA Layout]]
- Centre level: [[ACC Definitions]] and [[ACC Layout]]
- Folder rules: [[Content Hierarchy]]

Return to [[Home]] or [[Glossary]].
