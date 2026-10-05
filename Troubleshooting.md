# When a change does not appear

Start with the row for your symptom. The [[Test Locally]] tables are the authority for
game destinations; [[Content Hierarchy]] describes different, repository destinations.

| Symptom | Check and next action |
|---|---|
| No custom runway configuration | Use `community\runway_configs\local\<ICAO>.json`, not `community\local\<ICAO>`. Check the file's `airport` and configuration array. |
| No Community procedures label | That label belongs to procedure options, not runway configs. Install the correct file and check its source log. |
| File looks correct but is ignored | Show extensions in Explorer: rule out `.json.txt`. Check uppercase ICAO, JSON syntax, dataset folder, and restart. |
| Old values remain after editing | Check for another drop-in or hierarchy copy. Edit the file the source log names. Restart to clear per-process caches. |
| Procedure option has no effect | Match the game's abbreviated identifier and applicable runway/config ID. Check whether PROCS is using your personal picks. Initial climb applies to runway-start departures. |
| Runway flow is empty | Use padded identifiers such as `08L`; confirm that runway exists in the active navdata. |
| Sector split is missing | Install the three sector files together. Check influence airport codes and referenced sector/runway-configuration IDs. |
| Drawing is missing in one flow | Check dataset and object configuration filters; use IDs, not display names. An empty object `configs` array hides it everywhere. |
| Visual approach is missing | Check the `overrides` paths, matching sight-reference companion, procedure/variant IDs and build support. A valid approach file alone may not make a variant available. |
| Colours or skin did not change | Check the scope, its `colors.json` and local flag, any more-specific profile, and saved Settings → Skin choice. Catalog submission files need the documented preview installation. |
| Skin save is rejected | Run the skin validator. Unsupported keys/modes and missing capabilities can keep the last good skin or use Generic. |
| Merged files never arrive | A merge still needs publication. Remove your test copies, restore override flags, restart online, and check sync messages. |
| Route drop-in has no effect | Routes are managed and ignore the global override. Use [[Routes]]. |
| Validator cannot open a file/tool | Run from the clone root; quote paths containing spaces. Replace labelled placeholders with real values. |
| Procedure/constraint validator reports zero files unexpectedly | These scanners skip paths beneath ignored folders, including `.codex`, `Backups` and `Releases`. Put the clone in an ordinary folder such as Documents, then rerun. Do not treat zero scanned files as proof of your edit. |
| JSON parses but a validator fails | Syntax is only the first check. Read the named field/file; resolve schema, reference or hierarchy errors before submitting. |

## Find the log

Press Win+R and open:

```text
%APPDATA%\VoiceATCSimulator\logs
```

The current game log is `voiceatcsimulator.log`. Reproduce the problem after restarting
and inspect the relevant lines. Examples from current loaders:

```text
[CommunityLocalOverride] active=true
[ProcedureOptionsSync] lookup airport=VTBS source=dropin
[ConstraintsSync] lookup airport=VTBS source=dropin
[VisualProceduresSync] invalid local override for VTBS
```

These are message fragments, not promises that every dataset prints the same diagnostics.
Procedure/constraint lookups can also name `source=hierarchy`. A source message confirms
which file was selected; it does not prove every procedure identifier in it matches navdata.

## Check build support

Record the game build and Steam channel, not just the AIRAC. The AIRAC identifies navigation
data; it does not identify the game's supported content features. New features may be gated
to capable builds or specific channels. Do not edit release gates or manifests to force a
feature onto an older build. Link your validator result and ask a maintainer about support.

## Ask for help

Include your airport, game build/channel, AIRAC where relevant, source filename, exact game
destination, override state, expected result, observed result and the relevant log excerpt.
Share the small JSON file or PR link. Remove account details and credentials from anything you post.

Next: [[Test Locally]] or [[Validate and Submit]].
