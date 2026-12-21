+++
title = "MuseScore"
description = "MuseScore is the free, open-source notation editor many musicians use. Sheetmusic4J imports MuseScore .mscz and .mscx files, and uses MuseScore as the reference for how a score should look."
weight = 78
+++

## What Is MuseScore?

[MuseScore](https://musescore.org/) is a free, open-source music notation editor for Windows, macOS and Linux. You enter notes on a staff, and MuseScore engraves the score, plays it back and exports it to PDF, MIDI and MusicXML. Together with a large community site, [musescore.com](https://musescore.com/), where users share scores, it is one of the most widely used notation programs, and the one many people already have on their computer.

MuseScore saves its own format: an `.mscz` file is a ZIP archive that holds the score as an `.mscx` XML document (and a thumbnail and other extras), and a bare `.mscx` is that XML on its own.

## Why Sheetmusic4J Supports It

[MusicXML](/inspired-by/musicxml/) is the exchange format between notation programs, but a MuseScore user first has to export to it. Reading the native file means:

* **Open a score straight from MuseScore**, without the export step, and show it natively in JavaFX.
* **Fewer detours.** A `.mscz` ends up as the same `Score` model as every other format, so all views, the headless image rendering and the exporters (MusicXML, MIDI, ABC, LilyPond) work on it.

## MuseScore as the Reference

MuseScore is also the yardstick for the engraving of Sheetmusic4J. Release 0.1.0 compares every test score of every format, rendered on both AWT and JavaFX, with MuseScore's picture of the same music. The note spacing, beam slant, space between systems, repeats and endings were tuned until they looked like MuseScore's. The results and what still differs are in the [0.1.0 release post](/status/2026/20261221-release-0.1.0/).

## How Sheetmusic4J Uses MuseScore

The `core` module's `MuseScoreReader` reads MuseScore 3 and 4 scores, as an `.mscz` archive or a bare `.mscx` file. It finds the score document through the archive's container description, spells the pitches from MuseScore's MIDI number and tonal pitch class, shows accidentals where MuseScore wrote one, groups the beams like MuseScore does by default, and treats every staff and voice of a measure as its own timeline, with its gaps filled by invisible rests. The reader limits the size of what it unpacks, to protect against oversized archives.

The `ScoreFile` facade dispatches on the `.mscz` and `.mscx` extensions:

```java
Score score = ScoreFile.load(Path.of("my-song.mscz"));
```

Import is read-only: there is no `MuseScoreWriter`. To get a score into MuseScore, save it as [MusicXML](/inspired-by/musicxml/) and open that. A `.mxl` and an `.mscz` of the same song render the same way.

MuseScore stores far more than Sheetmusic4J reads or draws, so some scores will lose details. If a file doesn't load or look right, [an issue with the file attached](https://github.com/sheetmusic4j/sheetmusic4j/issues) is the best way to get it fixed.

More info: [musescore.org](https://musescore.org/).
