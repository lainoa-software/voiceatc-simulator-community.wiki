# Make an interface skin

A skin changes the session interface: bars, panels, fonts, controls and layout. It keeps
the same features. To change radar target colours or symbols, use [[Colours]] or [[Styles]].

## Choose a destination

| Kind | Repository location | Used when |
|---|---|---|
| Regional | `panels.json` beside a scope's `colors.json` | That profile supplies the airport's realistic interface |
| Catalog | `SKINS/<id>/panels.json` | The player chooses it in Settings → Skin |

Use [[Regional Skins]] for a facility display or [[Skin Catalog]] for an independently
selectable theme. Both use the same authoring language in [[Skin Authoring]].

## A small working example

This skin inherits Generic and changes three interface colour roles. It does not need
custom images, fonts or a new layout.

```json
{
  "name": "Harbour Blue",
  "author": "Your name",
  "extends": "generic",
  "tokens": {
    "colors": { "bar": "10233F", "panel": "0E1C33", "accent": "2F6DB5" }
  }
}
```

Replace the author before submitting. The example comes from the existing skin cookbook;
the full key reference is generated from the game's schema.

## Steps

1. Choose regional or catalog placement and create `panels.json` there.
2. Start with the example and change only the values you need.
3. From the community clone root, validate the real file path:

```powershell
python tools/validate_skin.py "SKINS/harbour-blue/panels.json"
```

For a regional skin, substitute its actual path, for example `L/LE/panels.json`.
A successful file prints `OK`. Errors identify the JSON property; fix them before testing.

## Preview locally

Follow [[Test Locally#colours-styles-and-skin-previews]]. The preview uses a local
colour-profile scope with `colors.json`, `panels.json` and a local override flag, even
when the eventual submission is a catalog skin. A local clone alone is not installed.

Select the skin in Settings → Skin. Inspect the top/bottom bars, a window, a datablock popup
and traffic strip with short and long labels. Check normal, selected, disabled and alert
states for contrast. On supported builds, saving the selected local skin reloads it live;
an invalid save keeps the last good appearance and reports errors.

## Validate and submit

From the clone root, run the appropriate package check too:

```powershell
python tools/skins_manifest.py --validate-only
```

For a regional skin use `python tools/color_profiles_manifest.py --validate-only` instead.
Follow [[Validate and Submit]], include an in-game screenshot and leave generated indexes
and channel gates to maintainers. Restore your previous local profile after testing.

## Common mistakes

- Putting an unpublished catalog file in the downloaded catalog directory and expecting it to register itself.
- Omitting `colors.json` beside a regional profile or local preview.
- Using `#` before token colours, unbundled fonts or unknown keys.
- Dropping or duplicating a feature while changing layout slots.
- Testing only on a build that supports a new layout and assuming older builds do too.

## Reference

[[Skin Authoring]] explains inheritance, roles, slots and examples. [[Regional Skins]]
and [[Skin Catalog]] cover placement. The [generated key reference](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/skins-reference.md)
remains in the repository; do not edit it by hand.
