# Arioso

**Printed music, made playable.** Open a scanned part or a PDF and Arioso reads it, shows you bar by bar where its
reading agrees with the page, lets you put right what it got wrong in a few gestures, and plays it back with you,
up to a performance view made for playing along.

![macOS 27](https://img.shields.io/badge/macOS-27-555.svg)
![Swift](https://img.shields.io/badge/Swift-6-F05138.svg)
![SwiftUI](https://img.shields.io/badge/SwiftUI-Liquid%20Glass-1F5FBF.svg)
![Status: alpha](https://img.shields.io/badge/status-alpha-A8301E.svg)
[![Licence: all rights reserved](https://img.shields.io/badge/licence-all%20rights%20reserved-555.svg)](LICENSE)

![Arioso comparing a printed page with its reading, every bar checked](media/screens/compare.png)

> This repository presents Arioso: what it does, how it looks, and how well it reads. The source code is not
> published.

## Why Arioso

Arioso began inside a clarinet practice tool that needed printed pages turned into music it could play along with,
not into a transcription to finish elsewhere. That need was better served by an engine of its own than by an adapter
around another reader, so Arioso became its own Mac app: one where a worn part opens, is checked against the page and is practised
straight away. It is also the core of a larger set of tools I want to build for musicians:
[the fuller story](docs/why-arioso.md).

## What it does

- **Reads** scans, photographs and PDFs: staves, notes and rests, accidentals, clefs, keys and meters, ties and
  slurs, dynamics and hairpins, articulations, ornaments, tuplets, barlines and repeats, and the page's words.
  Every page of a part is read and joined into one score.
- **Shows the reading against the page.** *Printed* is the page as printed, *Compare* puts what Arioso read
  directly under each printed line, *Read* is the score as Arioso engraves it. The scan is never hidden and never
  altered.
- **Points at what needs checking.** A bar whose rhythm does not add up, or that holds a mark Arioso could not
  name, is flagged where its ink is, with the reason in a musician's words ("Beat 2: likely 16th rather than
  eighth") and, when it can, the fix. One key applies the fix and goes to the next bar to check.
- **Corrects by hand** with one tool per kind of sign, held from the keyboard. Every correction, and every choice
  between two readings, can be taken back, and is applied again whenever the page is read again. *Read the Scans
  Again* starts over from the pages themselves.
- **Keeps your work** as you do it, with your place, your tempo and your settings. There is no Save to remember.
- **Plays** the part from any bar, at any tempo, with a count-in, a metronome, recorded instruments, a piano to
  play along with, and a loop from a start bar to an end bar.
- **Performs.** The part in lines of up to five bars that stand still, the line being played and the next in
  focus, each note blue while it sounds and grey once played.
- **Exports** MusicXML, compressed MusicXML, MIDI, and the engraved score as PDF or PNG, in concert or written
  pitch.

## See it

[![Arioso reading a page, then playing it in Perform](media/demo.gif)](media/demo.mp4)

<sub>A minute with Arioso, with sound: [`media/demo.mp4`](media/demo.mp4). Cyrille Rose, *40 Studies for Clarinet*, No. 1, read in full and checked bar by bar, then played in Perform on the recorded clarinet.</sub>

| | |
| --- | --- |
| ![Printed](media/screens/printed.png) | ![Read](media/screens/read.png) |
| *Printed*: the page as it is. | *Read*: the score as Arioso engraves it. |
| ![A bar to check](media/screens/check.png) | ![History](media/screens/history.png) |
| A bar to check, on the page as first read: the reason, and one key to say it is right and go on. | The same study checked bar by bar: every step is in History and can be taken back. |
| ![A correction tool](media/screens/tool.png) | ![Perform](media/screens/perform.png) |
| One tool per kind of sign: the Notes tool lights every note it read. | *Perform*: the lines stand still, the notes light as they sound. |
| ![Light](media/screens/compare-light.png) | |
| Light: a page by daylight. | |

## How well it reads

On 129 pages of Fauré's Piano Quintet No. 2 (an engraved edition, full score and parts), compared with the same
music's MusicXML, note by note:

| Reading | Accuracy | Time per page, words included |
| --- | --- | --- |
| Arioso, from the page's pixels (300 dpi) | 97.6 % | 2.3 s |
| Audiveris 5.11, from the same pixels | 90.6 % | 9 to 13 s |
| Arioso, from the PDF's own drawing (no pixels; Audiveris has no such path) | 99.7 % | 0.01 s (music only) |

[Audiveris](https://github.com/Audiveris/audiveris) is the open-source reference for reading printed music, and the
bar Arioso measures itself against. Thank you to Hervé Bitteur and the Audiveris contributors for years of open
work. Page by page, Arioso reads the parts better, while on the full score Audiveris is the more accurate of the two
whenever it finds the staves. This is one engraved piece, not a photographed or worn page, and Audiveris reads many more kinds of scores
than this test covers. The method, the per-part figures and the limits are in
[`docs/benchmarks.md`](docs/benchmarks.md).

The study in the screenshots, Rose's No. 1 as it comes with Arioso, reads all 419 of its notes right in pitch and
duration, compared with a transcription of the page.

### On a worn, low-resolution scan

Rose's *26 Études* for clarinet, first edition of 1879, is on IMSLP as a scan whose pages are 1024 pixels wide: a
staff space is about six pixels, and a stem is often less than one. Arioso reads it from the grey page itself.

![No. 1, bars 13–16 as printed in 1879, with Arioso's reading under them](media/screens/rose26-no1-crop.png)
<sub>No. 1, bars 13–16: the printed line, and Arioso's reading under it.</sub>

![No. 12, bars 9–12 as printed in 1879, with Arioso's reading under them: the dotted rhythms are not yet right](media/screens/rose26-no12-crop.png)
<sub>No. 12, bars 9–12: here the dotted rhythms are not yet right. Page images: Source gallica.bnf.fr / BnF, via [IMSLP](https://imslp.org/wiki/26_Etudes_for_Clarinet_Solo_(Rose,_Cyrille)).</sub>

| Pages | Notes right in pitch and duration |
| --- | ---: |
| Pages 1–3, transcribed in full | 88.2 % of 917 |
| Blind sample, pages 12, 21, 26 | 78.7 % of 253 |

It is not finished: about half the bars across the book still need a look, mostly on dense pages (sixteenth rests
under beams, ornaments, staccato dots). Details in
[`docs/benchmarks.md`](docs/benchmarks.md#a-worn-low-resolution-scan).

## Design

Arioso should work like a fine watch and look like a native Mac app: legible at a glance, every part with one
job, precise and immediate, calm in its motion, with complexity behind the glass. Two colours carry meaning and
only these: blue for what is held, selected or playing, vermilion for what to check. Both appearances are warm,
a page by daylight and a page by lamplight.

## How it is built

A native Mac app in Swift, with SwiftUI, Core Animation, Vision, AVFoundation and Swift Concurrency, and no
third-party code in the app. Everything runs on the Mac; no page and no score leaves it. The reading pipeline and
the rest of the app are described in [`docs/architecture.md`](docs/architecture.md).

## Status

Alpha, for macOS 27. Not yet available to download.

## Licence

© 2026 Aria Celeste. All rights reserved: see [`LICENSE`](LICENSE). Third-party material and thanks are in
[`CREDITS.md`](CREDITS.md).
