---
layout: page
permalink: /projects/
title: Projects
menu: true
order: 3
description: >
  Projects by Kasper Brandenburg: a fair map generator for The Settlers II 10th Anniversary, and this website.
---

# Projects

## Settlers II 10th Anniversary Map Generator

A seeded, **fair** map generator for **The Settlers II (10th Anniversary)**. It writes the game's own `.s2m` map files, plus the thumbnail the skirmish menu shows, and runs as **one small executable** for Windows, macOS and Linux. There is no installer, no runtime and no game files inside.

> **Unofficial fan project.** Not made, endorsed or supported by Blue Byte, Ubisoft or the owners of the game. "The Settlers" and "The Settlers II" are trademarks of their owners. The program contains no game assets; you need your own copy of the game (tested with the GOG edition) to play the maps.

![The generator: sliders, live preview and fairness report]({{ "/assets/img/projects/settlers2/ui-seafaring.png" | relative_url }})

**Links:** [Source on GitHub](https://github.com/kasperbrandenburg/settlers2-10th-mapgenerator) · [Download: coming soon, see Releases](https://github.com/kasperbrandenburg/settlers2-10th-mapgenerator/releases) · [Report an in-game test](https://github.com/kasperbrandenburg/settlers2-10th-mapgenerator/issues/new?template=ingame_test_report.yml)

### Features

- **Fair by construction.** Every player gets the same land, mountains, forests, rocks, ore, fish, animals and harbour options, either mirrored (2 and 4 players) or rotated (3, 5 and 6 players). A strict fairness gate measures it and refuses to export a map that is not fair. The original maps are 4–100 % unbalanced (median 60 %); generated maps are 0–4 %. It is equal opportunity, not equal outcome: neutral islands may differ, the home land never.
- **2–6 players, sizes 81–255.** Seven layouts (round island, ragged continent, river land, archipelago, lake district, mountain borders, seafaring), presets such as Islands, Continent, Highlands, Gold Rush and In the Woods, and 20+ sliders. There are four terrain families; only the summer family has been played in the game.
- **Harbours and seafaring.** Every layout gets harbour sites on the coast with a cleared, buildable area around each. The *Seafaring* layout adds neutral islands with resources and a deep sea.
- **Ore, rocks and animals** modelled on the statistics of the shipped maps: coherent ore patches, rock clumps, hunting animals and fish.
- **Stable generation.** Changing one slider changes only what it governs. You can re-roll just the forests, just the ore or just the islands and keep the land you like, and a "highlight what changed" switch shows the difference.
- **Reproducible.** The same version, seed and settings give the same files, byte for byte.
- **Honest thumbnails.** The thumbnail in the skirmish menu never reveals ore, rocks, animals or fish.

<table>
  <tr>
    <td><img src="{{ '/assets/img/projects/settlers2/preview-classic-4p.png' | relative_url }}" alt="Round island, 4 players"></td>
    <td><img src="{{ '/assets/img/projects/settlers2/preview-river-3p.png' | relative_url }}" alt="River land, 3 players"></td>
    <td><img src="{{ '/assets/img/projects/settlers2/preview-overlays.png' | relative_url }}" alt="Overlays for the map author"></td>
  </tr>
  <tr>
    <td>Round island, 4 players</td>
    <td>River land, 3 players</td>
    <td>Overlays for the map author</td>
  </tr>
</table>

### How to use it

1. **Download** the archive for your system from the [Releases page](https://github.com/kasperbrandenburg/settlers2-10th-mapgenerator/releases) (coming soon) and unpack it. Windows uses `.zip`; Linux and macOS use `.tar.gz`. On a Mac take `darwin-arm64` for Apple silicon or `darwin-amd64` for Intel. `SHA256SUMS` lets you verify the download.
2. **Start `s2mapgen`.** Double-click it on Windows and keep the console window open while you work. Your browser opens the generator. The binaries are not code-signed yet:
   - **macOS:** right-click and choose Open, or run `xattr -d com.apple.quarantine s2mapgen`.
   - **Windows:** in SmartScreen choose "More info" and then "Run anyway".
3. **Shape your map.** Pick a preset, layout, player count and size, move the sliders and press the dice for a new seed. The right-hand panel tells you whether every player gets the same.
4. **Export.** **Export map** writes `<name>.s2m` and `<name>.bmp` into `Documents/S2/maps`. Alternatively press **Download** and copy the two files there yourself.
5. **Play.** In the game, start a skirmish, choose your map in the list and play. Tip: choose "lots of goods" to try harbours and ships quickly.

Headless use from the command line:

```
s2mapgen generate OUTDIR --preset gold_rush --seed 7 --players 4 --layout river --set ore=70
```

Add `--hash` to print checksums, `--roll ore=3` to re-roll one part and `--help` for everything. `s2mapgen --version` shows the build.

### Status

Version 0.1.0 is the first public release, and it has **only been partly tested in the game itself**.

- **Confirmed in the game:** 2-player 125×125 maps of the round-island layout load, start and play, and the thumbnail is shown. Ore, rocks and animals were played. On a research test map built from the same harbour data the generator writes, harbour, shipyard, ship, expedition and shipping goods to another island all worked.
- **Not yet confirmed in the game:** 3-, 5- and 6-player maps, the river, lake, ragged and mountain-border layouts, most sizes other than 125, maps from the Seafaring layout itself, and terrain families other than summer. They pass the map editor checks and may well work.
- Seafaring is available for 2 and 4 players for now.

The most useful help is to play a generated map and tell me how it went: open an [in-game test report](https://github.com/kasperbrandenburg/settlers2-10th-mapgenerator/issues/new?template=ingame_test_report.yml). Details and known limits are in the [README](https://github.com/kasperbrandenburg/settlers2-10th-mapgenerator#status-and-known-limits). The project is licensed under Apache 2.0.

## This website

My personal site, built with [Jekyll](https://jekyllrb.com/) and the [Hydejack](https://hydejack.com/) theme and hosted on GitHub Pages. The source is on [GitHub](https://github.com/kasperbrandenburg/kasperbrandenburg.github.io).
