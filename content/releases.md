+++
title = "Sheetmusic4J Releases"
description = "Release notes and changelog for the Sheetmusic4J Java library, including new features, rendering fixes, and version history."
weight = 10
+++

## 2026-12-21, 0.1.0

MuseScore import, a much closer match with MuseScore's engraving, and far more complete export to MusicXML, ABC, LilyPond and MIDI. More info and details in [this blog post](/status/2026/20261221-release-0.1.0/).

**Breaking changes**: the `fxviewer` classes moved to new packages (see below), and the layout of nearly every score changes slightly because spacing, beams and system breaks now follow MuseScore.

* **Core**
  * **MuseScore (new)**: `MuseScoreReader` reads `.mscz` and `.mscx` files, registered as a `ScoreFormat` service so `ScoreFile` handles both extensions. Import only. New package `com.sheetmusic4j.core.musescore`, with `MuseScoreException` extending `ScoreFormatException`. A `.mxl` and a `.mscz` of the same song now render the same way.
  * **MIDI import** now writes proper notation: chords, voices, ties, beams, triplets, grand staves with a bass clef, key and time signatures, tempo, title and track names, and a final bar line. Parts without a track name are no longer called "Part 1".
  * **MusicXML**: reads bar lines, repeats, volta endings and system breaks. Parts, bar lines, repeats, endings, clef octaves and tuplet ratios are kept when writing.
  * **ABC**: several `V:` voices now play together, the clef of the `K:` line is used, a length after a chord (`[CEG]4`) is applied, dynamics, hairpins, text annotations and every lyric verse are read, each source line becomes a system, and a volta stops at its bar line. Far more of a score is kept when writing ABC, now as one tune with voices.
  * **LilyPond**: common and cut time print as C symbols, and part groups and styled text are written. Parts, voices and markings are kept when writing.
  * **Guitar Pro**: ties, repeats, alternate endings, bar lines, tempo marks, section names and chord names are imported. A tablature staff shows the fret of every note for guitars and basses. Streams are read without a temporary file.
  * **MIDI export** writes the title, signatures and staves, and holds tied notes.
  * `Articulation` gained `TENUTO` and `FERMATA`, plus staccatissimo and marcato.
  * Round-trip losses per sample and target format are recorded in `core/src/test/resources/roundtrip/losses.csv`, and `RoundTripTest` fails when a new loss appears.
* **Engraving and render**
  * Spacing, system breaks and beams follow MuseScore: notes are spaced like MuseScore, the start of a measure and the space between systems have the room of standard engraving, and beams slant along their notes. The default `staffSpacing` is now 65.
  * The line breaks written in a document are followed, also when its measures fit with a little squeezing. Bars are squeezed instead of leaving a single bar on the last system.
  * Key and time changes in the middle of a system are printed there. Common and cut time print as symbols.
  * New or improved drawing of repeat signs, first and second endings, fermata, tenuto, staccatissimo, marcato, hairpins, grace notes (level double beam, flag, slur below), accents (outside the staff, clear of a whole chord) and stacked texts above the staff.
  * Part names marked as not printed are no longer drawn.
  * `RenderSurface` has a new default method `fillQuad`. Custom surfaces draw flat beams until they override it.
  * The JavaFX-free view helpers moved from `fxviewer` to `render`, guarded by a new `ArchitectureTest`.
* **FX Viewer**
  * **Packages changed**: `SheetView`, `StripSheetView`, `NodeSheetView` and `FlyOverSheetView` are now in `com.sheetmusic4j.fxviewer.view`, and the JavaFX surfaces in `com.sheetmusic4j.fxviewer.surface`. Update your imports and your `module-info.java` when you `requires` or use these classes.
  * Fixed the playback cursor at staff system breaks (thanks to [Frozen-210](https://github.com/Frozen-210) for [pull request #10](https://github.com/sheetmusic4j/sheetmusic4j/pull/10)).
  * The strip's first note comes after an opening repeat barline.
* **FX Demo**
  * Opens `.mscz` and `.mscx` files, and compares the single strip in 2D and the 3D view from above with MuseScore.
  * The demo apps share their score chooser and load messages.
* **Quality and build**
  * Scores of every format are compared with MuseScore on both the AWT and JavaFX renderers. The mean similarity of notes and signs for MusicXML went from 43% to 71% and of the full image from 75% to 89%.
  * CI runs the JavaFX tests headless with JavaFX 26 (`mvn verify -Pheadless-tests`, JDK 24+). The published library keeps Java 21 and its own JavaFX version.
  * Many Sonar findings cleared and long methods split in the readers, writers and painter.

Thanks to [Frozen-210](https://github.com/Frozen-210) and [FDelporte](https://github.com/FDelporte) for their contributions to this release.

Full differences are listed on [GitHub > compare/v0.0.5...v0.1.0](https://github.com/sheetmusic4j/sheetmusic4j/compare/v0.0.5...v0.1.0)

## 2026-10-21, 0.0.5

LilyPond import and export, plus engraving improvements for tuplets and clefs. More info and details in [this blog post](/status/2026/20261021-release-0.0.5/).

* **Core**
  * **LilyPond (new)**: `LilyPondReader` and `LilyPondWriter` read and write `.ly` files, registered as a `ScoreFormat` service so `ScoreFile` handles the `.ly` extension. Supports `\relative`/`\fixed`/`\transpose`, all note-name languages, chords, ties, slurs, beams, tuplets, grace notes, repeats, `\partial`, multiple staves and voices, piano staves and staff groups, lyrics, chord names, dynamics, tempo and rehearsal marks, `\tag` and `\include`. Engraving tweaks and Scheme code are skipped. See [Inspired By: LilyPond](/inspired-by/lilypond/) and [issue #8](https://github.com/sheetmusic4j/sheetmusic4j/issues/8). Thanks to Dani_E2e on [Reddit](https://www.reddit.com/r/java/comments/1vapmf2/comment/p0ppvzf/) and Jurgen Lambrecht for the suggestion.
  * `LilyPondException` extends `ScoreFormatException`.
  * `Clef` gained `octaveChange` (treble clef with an 8 below or above).
  * `Tuplet` gained `actualNotes`, `normalNotes` and `placement`; the MusicXML reader and writer handle the tuplet `placement` attribute.
  * `Fraction` is now shared by the ABC reader/writer, with `Fraction.times`. New `KeySignature.alter(Step)` and `NoteType.quarters(dots)`.
* **Engraving and render**
  * Tuplet brackets and numbers go on the stem side (or the requested placement), clear beams, and support nested tuplets. `TupletPlacement` has a new `above` flag.
  * New glyphs for the octave clefs (G/F/C with 8 below, G with 8 above) and the percussion clef.
  * Note spacing uses `StrictMath` so layouts are identical on every CPU architecture.
* **FX Demo**
  * Opens `.ly` files, with a set of LilyPond sample scores and reference images.

Full differences are listed on [GitHub > compare/v0.0.4...v0.0.5](https://github.com/sheetmusic4j/sheetmusic4j/compare/v0.0.4...v0.0.5)

## 2026-10-16, 0.0.4

A big release with two new interactive views, a new module structure for rendering, and a thorough architectural cleanup. More info and details in [this blog post](/status/2026/20261016-release-0.0.4/).

* **New modules**
  * **`render`**: toolkit-neutral drawing of a `LayoutResult` through the `RenderSurface` abstraction. `ScorePainter`, `RenderSurface`, `RenderColor`, `NoteBackgroundStyle`, `SmuflGlyphs` and the Bravura font moved here from `fxviewer` (same `com.sheetmusic4j.render` package). `fxviewer` depends on it transitively, so existing `fxviewer` users don't need to change anything.
  * **`render-awt`**: headless rendering to images through AWT, with `AwtRenderSurface` and `HeadlessScoreImage.render(score, width)` returning a `BufferedImage`, no display or JavaFX needed.
  * All library modules are now proper JPMS modules with a `module-info.java`.
* **FX Viewer**
  * **`NodeSheetView` (new)**: a retained-mode view that builds a JavaFX scene graph with one `Group` per note, rest and chord, so each element can take mouse and keyboard events, effects and tooltips. Hover and selection are built in, with `setOnElementClicked`/`setOnElementHover` callbacks.
  * **`FlyOverSheetView` (new)**: a 3D variant of the strip view: the score lies on a sheet of paper, a perspective camera flies along it while it plays, a glowing ball per voice hops from note to note, and sounding noteheads light up.
  * `SheetView` gained play-along support: a `cursorTime` cursor on the playing system, `revealTime` to fill the page in note by note, and `pageColor`/`inkColor` properties.
  * `StripSheetView` gained `revealTime` and `pageColor`/`inkColor`, and barlines now line up across staves.
  * Performance and memory improvements: tiled layout drawing (only the visible region is painted) and a shared font cache.
* **Engraving**
  * The monolithic `Engraver` was split into focused packages (`analysis`, `page`, `spacing`, `staff`, `glyph`, `text`), guarded by new layout snapshot tests.
  * New `PlaybackTimeline` maps playback time to layout positions, used by the cursor and reveal features.
  * `LayoutResult.hitTest(x, y)` finds the note at a layout position, so canvas-based views can do picking too.
  * Fixed barline thickness.
* **Core**
  * New `ScoreFormat`, `ScoreReader` and `ScoreWriter` interfaces. All readers and writers implement them, `ScoreFile` dispatches through them, and additional formats can be plugged in as `ServiceLoader` services.
  * Format exceptions (`MusicXmlException`, `MidiException`, `AbcException`, `GuitarProException`) now share a common `ScoreFormatException` base class.
  * Exact rhythmic arithmetic with the new `Fraction` record and `MeasureTiming`.
  * Size limits on reading compressed files (`.mxl`, `.gp`) to guard against oversized archives.
* **FX Demo**
  * New `FlyOverDemoApp` and `NodeDemoApp` (drag notes to move them, Shift for sharp, Alt/Option for flat), available as the `-Pflyover` and `-Pnode` Maven profiles next to `-Pstrip`.
  * New "Report Visual Issue..." button that captures screenshots and a description to report rendering differences, see [CONTRIBUTING.md](https://github.com/sheetmusic4j/sheetmusic4j/blob/main/CONTRIBUTING.md).

Full differences are listed on [GitHub > compare/v0.0.3...v0.0.4](https://github.com/sheetmusic4j/sheetmusic4j/compare/v0.0.3...v0.0.4)

## 2026-07-30, 0.0.3

A small patch release that finishes wiring [ABC notation](/inspired-by/abc/) into the `ScoreFile` facade. More info and details in [this blog post](/status/2026/20260730-release-0.0.3/).

* **`ScoreFile`**
  * `ScoreFile.load()` and `ScoreFile.save()` now actually dispatch `.abc` files to `AbcReader` and `AbcWriter`. In 0.0.2 those classes existed, but the facade did not yet recognize the `.abc` extension, so loading or saving an ABC file through `ScoreFile` failed with an `Unsupported file extension` error. Direct use of `AbcReader`/`AbcWriter` was unaffected.
  * Added round-trip tests covering `.abc` load and save through the facade.

Full differences are listed on [GitHub > compare/v0.0.2...v0.0.3](https://github.com/sheetmusic4j/sheetmusic4j/compare/v0.0.2...v0.0.3)

## 2026-07-29, 0.0.2

The second release of Sheetmusic4J, focused on two new input formats and a broad round of rendering improvements. More info and details in [this blog post](/status/2026/20260729-release-0.0.2/).

* **ABC notation (new)**
  * Import **and** export of [ABC music notation](/inspired-by/abc/) files (`.abc`), via new `AbcReader` and `AbcWriter` classes in `core`.
  * Coverage includes keys and modes, unit note length, meter, tuplets, ties and slurs, grace notes, decorations (staccato/accent/roll/bow), barline styles, repeats and 1st/2nd endings, guitar chord symbols, lyrics, and multi-line `T:` titles/subtitles, with round-trip tests.
* **Guitar Pro (new, experimental)**
  * Basic import of [Guitar Pro](/inspired-by/guitarpro/) 7/8 files (`.gp`, load only), reading the GPIF XML payload with the JDK only (no third-party dependency). Guitar Pro is not an open format; this support is based on the community's documented reverse-engineering of it. Added to gauge how people want to use it, so feedback is very welcome. Older binary formats (`.gp3`/`.gp4`/`.gp5`/`.gpx`) are not supported.
* **`ScoreFile`**
  * The facade now dispatches on `.abc` (load/save) and `.gp` (load only) in addition to `.musicxml`, `.xml`, `.mxl`, `.mid`, and `.midi`.
* **Engraving**
  * Grace notes render as small flagged/beamed notes with a connecting curve, with the beam raked to follow the run's pitch contour and horizontal space reserved for the group.
  * Distinct flag glyphs for 32nd/64th/128th notes, and a dedicated double-whole (breve) notehead.
  * Ties and slurs default to the opposite side of the stem; the tuplet bracket is omitted when the run already beams cleanly.
  * Barline styles, repeat dots and voltas/endings; articulations hug the notehead; chord symbols sit closer to the staff; improved title/subtitle clearance and accidental spacing.
* **FX Viewer**
  * New `NoteBackgroundStyle` API to configure the rounded-rectangle highlight drawn behind a note (defaults/tight presets, measured in staff-line gaps).
  * Fixed a crash on large scores by rendering through a windowed single canvas instead of one oversized texture.
* **FX Demo**
  * Reorganized into focused packages, added a standalone `StripDemoApp` play-along demo, and added image-based side-by-side comparison alongside the PDF view.
* **Under the hood**
  * Introduced logging via SLF4J in the library (Log4j2 binding in the demo app).
  * MusicXML reader now merges multiple `<attributes>` blocks per part instead of overwriting, and MIDI import produces fewer spurious rests.

Full differences are listed on [GitHub > compare/v0.0.1...v0.0.2](https://github.com/sheetmusic4j/sheetmusic4j/compare/v0.0.1...v0.0.2)

## 2026-07-23, 0.0.1

The first release of Sheetmusic4J, published to gauge interest in a native Java(FX) sheet music library before investing further. More info and details in [this blog post](/status/2026/20260723-release-0.0.1/).

* **Core**
  * Domain model for `Score`, `Part`, `Measure`, `Note`, `Chord`, `Rest`, `Clef`, `KeySignature`, `TimeSignature`, `Harmony`, `Lyric`, and more.
  * Loading and saving of MusicXML 4.0 files.
  * Importing and exporting MIDI files (`javax.sound.midi`).
  * `ScoreFile` convenience facade that dispatches to the right reader/writer based on file extension (`.musicxml`, `.xml`, `.mxl`, `.mid`, `.midi`).
* **Engraving**
  * Framework-agnostic layout engine (no JavaFX dependency) that positions staves, measures, clefs, and notes from a `Score` into a `LayoutResult`.
  * Support for beams, ties and slurs, tuplets, dynamics hairpins, articulations, directions (words, tempo, dynamics), rehearsal marks, chord symbols, lyrics, and part groups (brackets/braces across parts).
* **FX Viewer**
  * `SheetView`, a JavaFX `Region` rendering a `Score` on a `Canvas`, with zoom and configurable system width.
  * `StripSheetView`, a one-line play-along view with a fixed cursor and live per-note highlighting, driven by `cursorTime`.
* **FX Demo**
  * Standalone JavaFX demo application to load MusicXML/MIDI files, inspect the score, and view debug information, with a companion PDF side-by-side view for checking rendering fidelity.

The full source is available on [github.com/sheetmusic4j/sheetmusic4j](https://github.com/sheetmusic4j/sheetmusic4j).