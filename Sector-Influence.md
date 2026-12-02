# Sector influence (retired)

`sector_influence.json` is retired. Active airport selection is now stated per setup: each layout's
`airports` list in [[TMA Structure]] says which airports that layout activates, and seats work airspace only
without per-seat airport lists. Traffic routes by geometry and coordination rules, and a projected polygon that
passes over a neighbouring airport assigns nothing by itself.

A bundle of yours that still holds `sector_influence.json` converts itself the first time the game loads it, and
the original stays beside the new file as `sector_influence.json.pre-schema2`.

Return to [[Home]].
