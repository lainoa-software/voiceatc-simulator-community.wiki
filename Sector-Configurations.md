# Sector configurations (retired)

`sector_configs.json` is retired. Who works which sector, from which frequency, is now part of
[[TMA Structure]]: each layout lists the active `airports` and the seats (`positions[]`) a player can pick, and
every seat carries its `unit`, `sector`, `name`, `code`, `frequency` and optional `zones`. Nothing is grouped per
configuration file any more, because a configuration is a layout.

A bundle of yours that still holds `sector_configs.json` converts itself the first time the game loads it, and the
original stays beside the new file as `sector_configs.json.pre-schema2`.

Return to [[Home]].
