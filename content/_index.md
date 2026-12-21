+++
title = "Sheetmusic4J — Sheet Music Rendering for Java & JavaFX"
description = "Open-source Java library to read and write MusicXML, MIDI, ABC and LilyPond and render sheet music natively in JavaFX. No WebView. Page, strip and 3D fly-over views, play-along cursor."
type = "home"
+++

<div class="sm4j-hero">
  <img class="sm4j-hero-logo" src="/img/logo/sheetmusic4j.png" alt="Sheetmusic4J logo" loading="eager">
  <h1 class="sm4j-hero-title">Sheetmusic4J for Java &amp; JavaFX</h1>
  <p class="sm4j-hero-sub">
    Parse and render sheet music in Java(FX).
    <br/>
    <strong>No WebView required.</strong>
  </p>
  <p class="sm4j-hero-release"><span class="sm4j-hero-dot"></span> Latest release: <a href="/releases/">v{{< param "release.latest.version" >}} &middot; {{< param "release.latest.date" >}}</a> &middot; <a href="{{< param "release.latest.post" >}}">Read more</a></p>
  <p class="sm4j-hero-cta">
    <a class="sm4j-btn sm4j-btn-primary" href="#quick-start"><i class="fas fa-rocket"></i> Get Started</a>
    <a class="sm4j-btn sm4j-btn-ghost" href="https://github.com/sheetmusic4j/sheetmusic4j" target="_blank"><i class="fab fa-github"></i> View on GitHub</a>
  </p>
</div>

**Sheetmusic4J is an open-source Java library that reads and writes MusicXML, MIDI, ABC notation and LilyPond, and reads MuseScore and Guitar Pro files, as Java objects and renders them as native JavaFX music sheet views: no WebView, no browser engine, no JavaScript bridge.**

## Quick start

Sheetmusic4J requires **Java 21 or higher** and is available from Maven Central. Add the `fxviewer` dependency (it includes the `core` library):

{{< tabs >}}
{{% tab title="Maven" %}}
```xml
<dependency>
    <groupId>com.sheetmusic4j</groupId>
    <artifactId>fxviewer</artifactId>
    <version>{{< param "release.latest.version" >}}</version>
</dependency>
```
{{% /tab %}}
{{% tab title="Gradle (Kotlin)" %}}
```kotlin
implementation("com.sheetmusic4j:fxviewer:{{< param "release.latest.version" >}}")
```
{{% /tab %}}
{{% tab title="Gradle (Groovy)" %}}
```groovy
implementation "com.sheetmusic4j:fxviewer:{{< param "release.latest.version" >}}"
```
{{% /tab %}}
{{< /tabs >}}

Then load a file and drop the view into your scene:

```java
Score score = ScoreFile.load(Path.of("song.musicxml"));

SheetView sheetView = new SheetView();
sheetView.setScore(score);

stage.setScene(new Scene(new ScrollPane(sheetView), 900, 600));
stage.show();
```

See the [code examples](/code-examples/) for the full, runnable application, core-only (parse/generate) usage, and play-along cursor/highlighting.

**Watch:** an introduction to Sheetmusic4J — Render Interactive Sheet Music in JavaFX (MusicXML Library).

{{< youtube D2uaHpvC9ao >}}

## Why Sheetmusic4J

{{< cards >}}
  {{% card title="Native JavaFX rendering" icon="fas fa-bolt" %}}
Drawn straight to a JavaFX `Canvas`. No browser, no JS bridge. It's just a `Node`.
  {{% /card %}}
  {{% card title="Parse &amp; generate" icon="fas fa-code" %}}
Read MusicXML into typed Java objects, and write valid files back out.
  {{% /card %}}
  {{% card title="Modern, minimal Java" icon="fab fa-java" %}}
Built on Java 21 LTS with Records, a small, maintainable codebase.
  {{% /card %}}
  {{% card title="Lightweight &amp; offline-first" icon="fas fa-feather" %}}
Needs only `javafx.graphics`. Fast startup, tiny jlink footprint, no network.
  {{% /card %}}
{{< /cards >}}

Wondering about the standards behind it? Read what [inspired Sheetmusic4J](/inspired-by/): MusicXML, OpenSheetMusicDisplay, MIDI, ABC notation, LilyPond, MuseScore, Guitar Pro, SMuFL, the Bravura music font, and the MusicXML.com test files. And check the [sheetmusic terminology](/notation-terminology/) glossary to see which class/method draws which notation element.

The sources of this project are available on [github.com/sheetmusic4j/sheetmusic4j](https://github.com/sheetmusic4j/sheetmusic4j).

## Used By

**[MelodyMatrix](https://melodymatrix.rocks/)** is a cross-platform MIDI recording and visualization app (Java, Kotlin, JavaFX) that turns live keyboard performances into real-time visual displays, including piano roll, staff notation, guitar fretboard, and chord diagrams. It uses Sheetmusic4J for its staff notation view.

![MelodyMatrix staff notation view, rendered with Sheetmusic4J](/img/melodymatrix/screenshot.png)

Building something with Sheetmusic4J? [Let us know](https://github.com/sheetmusic4j/sheetmusic4j/issues) and we'll add it here.

## Current status

Sheetmusic4J **v{{< param "release.latest.version" >}}** is on Maven Central and already powers the staff notation view in [MelodyMatrix](https://melodymatrix.rocks/). It reads and writes MusicXML, [MIDI](/inspired-by/midi/), [ABC notation](/inspired-by/abc/) and [LilyPond](/inspired-by/lilypond/) through a single `ScoreFile` facade, imports [MuseScore](/inspired-by/musescore/) and [Guitar Pro](/inspired-by/guitarpro/) 7/8 files (the latter experimental), and renders scores natively in JavaFX: a page view with a play-along cursor, a one-line strip view, a 3D fly-over view, and an interactive `NodeSheetView` with clickable, selectable notes. A toolkit-neutral `render` module and a headless `render-awt` module render the same scores to images without JavaFX. Next up: steadily better engraving fidelity across real-world scores, driven by your [visual issue reports](https://github.com/sheetmusic4j/sheetmusic4j/blob/main/CONTRIBUTING.md).

**Like where this is going?** [Star the project on GitHub](https://github.com/sheetmusic4j/sheetmusic4j) to follow along, and [tell us what you're building](https://github.com/sheetmusic4j/sheetmusic4j/issues) with it: your use cases decide what comes next.

Latest updates:

{{< latest-status 4 >}}

Follow the progress in the [status posts](/status/) and check the [release notes](/releases/) for the latest changes.

## Related projects

Sheetmusic4J follows the same approach as [Lottie4J](https://lottie4j.com/): parse a standard file format into typed Java objects and render it natively in JavaFX, without a WebView. Lottie4J does it for Lottie animations, Sheetmusic4J for MusicXML scores, and both are built on Java 21 with the same minimal, `javafx.graphics`-only footprint. See also [MelodyMatrix](https://melodymatrix.rocks/), the MIDI recording and visualization app that uses Sheetmusic4J for its staff notation view.
