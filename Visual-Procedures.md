# Add a charted visual approach

Use this guide for a named, officially charted IFR visual approach. Generic visual
approaches, circling procedures and invented landmark routes are not community approach files.

## Prerequisites

- An accessible, current official chart or authorised ANSP source.
- The target airport and runway in your game navdata.
- A game build supporting the visual approach and sight-reference features you are testing.
- The chart's procedure names, geometry, restrictions and actual reportable sight objects.

## Where the files go

All three source types belong in the same repository airport folder:

| File | Role |
|---|---|
| `visual_procedures.json` | Named approach, runway variants and ordered legs |
| `visual_sight_references.json` | Independently sourced visible objects, matched to procedure/variant IDs |
| `visual_go_arounds.json` | A go-around only when the official chart publishes one |

A current client needs a valid sight-reference companion for each intended playable variant.
Do not invent a companion just to make a variant appear. A missing go-around is meaningful:
the controller must give the appropriate instructions instead of the file inventing a route.

## Worked example

Use the existing [San Francisco airport folder](https://github.com/lainoa-software/voiceatc-simulator-community/tree/main/K/KZOA/SFO_TMA/KSFO)
as a complete companion-file example. Open its approach, sight-reference and go-around files
side by side. Follow one matching `procedure_id` and `variant_id` across the files.
Keep its cited evidence with the example; do not relabel its geometry for another airport.

The full documents are linked rather than abbreviated into an empty `procedures` array:
an empty skeleton is not a usable visual approach. Exact fields and geometry rules are in
the [visual-procedure contract](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/visual-procedures.md#schema).

## Steps

1. Find the airport's existing repository folder. Reuse its terminal scope.
2. Transcribe the official approach into the documented schema: stable IDs, runway,
   entry, sight anchor and ordered legs, with the published constraints.
3. Keep genuine same-runway branches as separate variants where the chart supports them.
4. Add sourced sight objects with the matching IDs and an authored default for each
   playable variant. A route label does not establish the geometry of a visible object.
5. Add the charted go-around if one exists; keep the correct terminal policy and real
   leg types rather than fabricating a holding fix or straight segments.
6. Record source URL, effective date/cycle and checked date as the contract requires.
   Put operational facts in JSON; do not commit chart PDFs or copied chart artwork.

## Test locally

Install the files using [[Test Locally#visual-procedures-and-their-companion-files]].
They go in separate dataset `overrides` directories, all named for the same airport.
Restart after edits.

Check that each intended named variant is selectable, then inspect its preview against
the chart. In a session, check entry selection, sight report, clearance, each turn/arc,
altitude and speed restrictions, final capture and landing. Where a charted go-around is
present, check that it follows the matching variant's route. Do not treat a selectable
name or passing JSON validation as proof of the flown geometry.

## Validate

Run from the community clone root:

```powershell
python tools/visual_procedures_manifest.py --validate-sources
python tools/visual_sight_references_manifest.py --validate-sources
python tools/visual_go_arounds_manifest.py --validate-sources
python tools/content_hierarchy.py --validate-only
```

The validators check their source documents and cross-references. Fix any named field,
geometry or sibling-ID error. Do not generate a manifest to make the source pass.

## Submit

Follow [[Validate and Submit]]. Include the related source files together, chart evidence,
game build/channel and your per-variant checks. If a source does not support a sight
object or branch, describe what is withheld rather than filling the gap from memory.

## Common mistakes

- Installing visuals under `local` instead of `overrides`.
- Matching the approach name but not its procedure/variant IDs in companions.
- Supplying a sight label without independent object geometry and evidence.
- Turning a published arc into a straight chord, or reversing its turn direction.
- Treating a generic visual or circling path as a named charted IFR visual.

## Reference

The repository owns the complete [schemas, source rules and review checklist](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/visual-procedures.md).
The wiki owns this contributor workflow. Return to [[Home]] or [[Troubleshooting]].

## AIRAC variants

See [[AIRAC Variants]] for complete Bundled/Latest replacements and matching-tier references.
