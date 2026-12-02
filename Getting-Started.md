# Getting started

You need aviation knowledge for the area you are modelling, but you do not need to
be a programmer. Choose one small change and keep a working original to compare with it.

## Choose how to contribute

- **Files:** use this guide for airport data, sectors, drawings, colours and styles.
- **Routes:** use the [website route editor](https://voiceatcsimulator.com/contribute/routes/)
  and [[Routes]]. It does not require a local Git clone.

## Set up your workspace

1. Install a plain-text editor such as [Visual Studio Code](https://code.visualstudio.com/),
   [Python 3.11 or later](https://www.python.org/downloads/), and
   [GitHub Desktop](https://desktop.github.com/). The repository checks run on Python 3.11.
2. Sign in to GitHub. Open the
   [community repository](https://github.com/lainoa-software/voiceatc-simulator-community)
   and choose **Fork**. A fork is your own copy on GitHub.
3. In GitHub Desktop, clone your fork into a folder you can find again. A clone is
   the editable copy on your computer. Open that folder in your editor.
4. Create a branch for the change, for example `bangkok-runway-configs`.
   A branch keeps this work separate from other contributions.
5. Open PowerShell in the clone's root: the folder containing `README.md`, `tools`
   and `documentation`. All validator commands in this wiki run there.

Check Python:

```powershell
python --version
```

If Windows opens the Store or cannot find Python, finish installing Python and reopen
PowerShell. If your installation uses `py`, substitute `py -3` for `python` in the commands.

You need a fork to submit a file contribution, not to try a JSON file locally.
You may first download an example and follow [[Test Locally]].

## Two places for your files

| Place | Purpose |
|---|---|
| Your repository clone | Edit source data, run validators, commit and submit |
| `%APPDATA%\VoiceATCSimulator` | Install a test copy for the game to read |

The game does not scan your repository clone. A repository filename such as
`runway_configs.json` may become `VTBS.json` in a game drop-in folder. Use the exact
mapping in [[Test Locally]]; do not guess a folder from the airport name.

## JSON basics

- Save plain text with the `.json` extension. Turn on **File name extensions** in
  Windows Explorer so the file does not become `VTBS.json.txt`.
- Keys and text use straight double quotes. Numbers and `true`/`false` do not.
- JSON allows neither comments nor a comma after the final item.
- Keep identifiers exactly as the data requires: ICAO airport codes, zero-padded
  runways such as `08L`, and the procedure identifiers used by your navdata.
- Where a guide uses a coordinate pair, its order is `[latitude, longitude]`.
  Other schemas use named fields; follow that guide rather than converting them blindly.

For a syntax-only check from the clone root, replace `path/to/file.json` with your file:

```powershell
python -m json.tool "path/to/file.json"
```

A parsed document confirms JSON syntax, not correct aviation data. Use the file's
validator and inspect its behavior in the game too. CI handles formatting and generated
indexes; you do not need Node.js, Prettier or manifest-generation commands for these guides.

## Evidence and compatibility

Use an official chart, AIP, ANSP publication, or another source accepted by the relevant
guide. State the source and effective date in the pull request. Do not copy a neighbour's
operating rules and merely rename the airport.

The repository can contain features that an older installed game does not support.
Record your game build and Steam channel when testing. A successful JSON check does not
prove that your build reads every field; see [[Troubleshooting]].

Next: [[Your First Contribution]], or choose your task on [[Home]].
