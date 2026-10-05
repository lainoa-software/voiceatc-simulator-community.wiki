# The skins catalog: make and submit a skin

A **skin** changes how the session interface looks: the bars across the screen, the panels, the datablock
popups and the traffic strip. Skins reach players in two ways:

- A **regional skin** is a `panels.json` beside a `colors.json` (see
  [session skins](https://github.com/lainoa-software/voiceatc-simulator-community/wiki/Regional-Skins)). The airports under that folder use it by default, so the
  community decides how each airport looks.
- A **catalog skin** is not tied to a place. It lives in `SKINS/<id>/panels.json` and a player picks it in
  Settings, Skin, either for every airport or for one airport.

This page is about catalog skins. How a `panels.json` is written (tokens, primitives, components, `extends`) and
the rule that **a skin changes the look, never the features** are in the [skins modding guide](https://github.com/lainoa-software/voiceatc-simulator-community/wiki/Skin-Authoring);
every key is in the [skin key reference](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/skins-reference.md).

## Make one

1. Pick an id: a lowercase slug of letters, digits and single hyphens, at most 40 characters, for example
   `harbour-blue`. `generic` and `realistic` are taken by the game.
2. Create `SKINS/<id>/panels.json` with `"extends": "generic"` (or another skin: `scope:L/LE`, `skin:<id>`)
   and write only what you change; everything else keeps the base's value. The
   [cookbook](https://github.com/lainoa-software/voiceatc-simulator-community/wiki/Skin-Authoring#cookbook) has small starting points.
3. Add the metadata the picker shows:

   | Key | Required | Rule |
   |---|---|---|
   | `name` | yes | the name in the list, 1 to 40 characters, one line, unique among catalog skins ignoring case |
   | `author` | yes | who made it, 1 to 60 characters, one line |
   | `description` | no | one sentence about the look, up to 200 characters |

   Metadata is text for people. It is never a skin value and the game never applies it.
4. Optionally add `SKINS/<id>/README.md` with notes (what it is based on, credits). It is for reviewers and
   is not shipped to players.

```json
{
  "name": "Harbour Blue",
  "author": "Jane Modder",
  "description": "Cool blue bevelled cells with upper-case chrome.",
  "extends": "generic",
  "tokens": {
    "colors": { "bar": "1F3555", "edge": "35527D" },
    "fonts": { "text": "barlow_semi_condensed" },
    "case": "upper",
    "bevel": { "width": 2 }
  },
  "primitives": {
    "bar_cell": { "states": { "normal": { "box": { "kind": "bevel", "fill": "bar" } } } }
  }
}
```

## What you can and cannot change

- **Tokens**: colour roles (plain hex `RRGGBB` or `RRGGBBAA`, without a `#`; a skin may add its own roles),
  font roles (`noto_sans`, `courier_prime`, `barlow_semi_condensed`; no font files), type sizes, case and bevel.
  Players can recolour any role in game. They cannot change the structure.
- **Primitives and components**: how each control is drawn and which layout mode each part of the screen uses,
  with every feature placed exactly once ([slots and parity](https://github.com/lainoa-software/voiceatc-simulator-community/wiki/Skin-Authoring#slots-and-parity)).
- **Nothing else.** An unknown key is rejected with a "did you mean" hint, and so is any other file in the folder
  (only `panels.json` and an optional `README.md`). A skin cannot add a feature, rename one, or imitate a field of
  a real system the game does not simulate. A file may not exceed 16 KiB, and must set at least one of `extends`,
  `tokens`, `primitives` or `components`, not only metadata.

## Preview before you submit

Follow [[Test Locally#colours-styles-and-skin-previews]] to install the unpublished
skin in a local profile scope. Copying it to your clone does not install it in the game.
Select it in Settings → Skin and use the visual checklist in [[Skins#preview-locally]].

From the community clone root run:

```powershell
python tools/validate_skin.py "SKINS/harbour-blue/panels.json"
python tools/skins_manifest.py --validate-only
```

Replace `harbour-blue` with your ID. Both commands must pass. Include an in-game
screenshot in your pull request.

## Submit

Open a pull request to `main` that adds only your `SKINS/<id>/` folder. Do not edit anything under `.voiceatc/`
(the release writes it), and do not touch the gates: a maintainer decides when the catalog reaches which
game build.

## How it ships (maintainers)

See the [catalog publication contract](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/skins-catalog.md#how-it-ships-maintainers).

Next: [[Validate and Submit]] or [[Troubleshooting]].
