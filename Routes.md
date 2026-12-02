# Share a flight route

Use the [website route editor](https://voiceatcsimulator.com/contribute/routes/) to contribute
a real filed route between two airports. A valid player route can be used ahead of the
generated route for that airport pair. This is a different workflow from editing runway
configurations or selecting SIDs and STARs in [[Procedure Options]].

## Prerequisites

Know the origin and destination ICAO codes, the applicable navigation-data cycle and a
supported real routing. Use the tier shown by the editor: **Current** is for subscriber
navdata; **Offline** is for the bundled fallback cycle. A route valid in one may not be
valid in the other. Sign in when the site requests it to submit.

## Example format

The existing route contract uses this syntax example:

```text
LEMH DCT MAMEB DCT LEPA
```

It illustrates origin, direct segments and destination. It is not a promise that the route
passes today's cycle or terminal-entry rules. Use a route supported by the editor's
selected navdata and validation; never submit a tutorial string as a new operational route.

## Steps

1. Open the route editor and choose the intended data tier.
2. Enter the origin and destination ICAOs and select **Load pair**.
3. Review the existing routes before adding a duplicate. Enter your proposed route and
   resolve the editor's syntax feedback before adding it to the queue.
4. Review the queued changes. For a batch, use **Validate the list** and inspect each
   rejected row rather than assuming the entire paste succeeded.
5. Stop here for a draft-only check. Queuing is not publication.
6. For a real contribution, sign in and use **Publish**. Read the resulting receipt,
   validation result and any review/publication status before assuming it reached players.

The exact stage shown on the receipt is the authority. Acceptance and release are distinct;
a button labelled Publish does not establish that a release finished. Do not repeatedly
resubmit a waiting change, and do not close/reopen a linked PR as a retry mechanism.

## Test and verify

Route files have no supported game-local drop-in here. The global local-override flag
does not replace route selection or suppress managed route sync. Validate a draft in the
website without sending a practice submission.

After a real change has been accepted and published, restart the game online and use
the same data tier/cycle. Inspect the route for the affected airport pair. A pair can have
several variants, so one flight need not demonstrate every submitted variant.

## Fix a rejected or outdated route

Read the named point, airway or terminal-entry failure, then re-check the route against
the selected cycle. Player routes are rechecked as navdata changes. An invalid variant
may be marked deprecated and omitted from the published overlay while its source remains;
use the site's status and editing flow to correct it. Generated routes remain the fallback.

## File locations and advanced validation

The website manages source files under `ROUTES/player/current/` and
`ROUTES/player/default/`. These are data tiers, not folders to rename at AIRAC rollover.
Prefer the website workflow; advanced manual changes must follow the
[player-route contract](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/ROUTES/player/README.md)
and, from the community clone root, pass:

```powershell
python tools/player_routes_manifest.py --validate-only
```

That repository check is not a substitute for the live-cycle routing check. Do not hand-edit
generated route TSVs, private generator inputs or publication metadata to contribute a route.

## Common mistakes

- Confusing Current and Offline navdata tiers.
- Copying SID/STAR names or runway designators into the enroute route string.
- Assuming syntax validation proves every airway and endpoint exists in the cycle.
- Expecting `community/routes/local/routes.tsv` to replace managed routes.
- Assuming a queued draft or a merged change is already downloaded by the game.

Maintainer pipeline details: [route publication](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/routes-publication.md).
Return to [[Home]] or [[Troubleshooting]].
