# TMA file (retired)

The `tma.json` layout is retired. A terminal bundle now files each fact once, in the file of the level that owns it:

- [[TMA Structure]] (`tma_structure.json`): the units, zones, layouts, positions and TMA-wide configurations.
- [[TMA Coordination]] (`tma_coordination.json`): the letters of agreement.
- [[Sector Definitions]] (`sector_definitions.json`): the sector volumes every layout refers to.
- [[ACC Structure]] and [[ACC Coordination]]: a FIR's centre units and its centre-to-centre letters, in the FIR
  folder instead of a terminal one.

A bundle of yours that still holds `tma.json` converts itself the first time the game loads it, and the original
stays beside the new files as `tma.json.pre-schema2`.

Return to [[Home]].
