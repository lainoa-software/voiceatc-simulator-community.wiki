# VoiceATC Simulator modding wiki

Improve an airport, draw a sector, share a route, or make a radar display your own.
This wiki takes you from your first edit to a contribution other players can use.

**New here?** Read [[Getting Started]], then follow [[Your First Contribution]].
You can test supported local files before opening a pull request. You do not need
to register an airport on GitHub just to test its runway configurations.

## Choose a task

| I want to… | Start here |
|---|---|
| Change arrival and departure runway combinations | [[Runway Configs]] |
| Choose which procedures traffic uses, or set initial climbs | [[Procedure Options]] |
| Correct a published STAR altitude restriction | [[Constraints]] |
| Add a named charted visual approach | [[Visual Procedures]] |
| Define controller airspace and traffic ownership | [[Sector Definitions]] → [[TMA Structure]] → [[TMA Coordination]] |
| File a FIR's centre units and their centre-to-centre letters | [[ACC Structure]] and [[ACC Coordination]] |
| Add minimum vectoring altitudes | [[MVA]] |
| Draw radar lines, polygons or labels | [[Misc Drawings]] |
| Choose which fixes and navaids the radar map shows, and which layers start on | [[Map Display]] |
| Change radar colours or aircraft symbols | [[Colours]] and [[Styles]] |
| Share a filed route between airports | [[Routes]] |
| Add an airport that has no community files yet | [[Airport]] |

## Recommended workflow

1. Choose a task above and copy its working example.
2. Edit your own copy using the guide.
3. [[Test Locally]] and check the result described by that guide.
4. [[Validate and Submit]] when the change is ready to share.
5. After review and publication, remove your test copy and restart the game to check the downloaded result.

Routes use the website workflow described in [[Routes]], rather than a local file drop-in.

## Before you start

For file contributions, [[Getting Started]] explains the editor, Python and GitHub setup.
Use current authoritative sources for aviation data. Keep the chart reference with your
contribution; individual guides explain when source metadata also belongs in the JSON.

## Content hierarchy

The [[Content Hierarchy]] reference explains repository folders. It is different from
the game's local testing layout. Start with the task you want to do; you do not need
to create every hierarchy level or every kind of file.

## Validation checklist

Use the checklist in [[Validate and Submit]]. If something does not appear in the game,
start with [[Troubleshooting]]. Terms such as drop-in, scope and manifest are in [[Glossary]].

## Common mistakes

The most common mix-up is copying a file to the repository and expecting the game to
find it there. [[Test Locally]] gives the separate game destination for every supported kind.

## Maintainers

Publication, generated data and compatibility rules live in the repository:
[route publication](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/routes-publication.md),
[channel gates](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/channel-gates.md),
and [hierarchy authority](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/CONTENT_HIERARCHY.md).
