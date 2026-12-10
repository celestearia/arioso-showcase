# How Arioso is built

Arioso is a native Mac app written in Swift. The app target uses only Apple's frameworks: SwiftUI and
Core Animation for the interface, Core Graphics, Core Text, ImageIO and PDFKit for pages and engraving, Vision
for the words on a page, AVFoundation for sound and listening, and Swift Concurrency throughout. Everything runs on
the Mac; no page and no score leaves it.

## Reading a page

A page goes through one pipeline, stage by stage:

| Stage | What it does |
| --- | --- |
| Ingest | Opens an image or a PDF page. A PDF page that carries engraved vector music is read from its drawing, not its pixels. |
| Threshold and deskew | Turns the grey page into ink and paper and straightens it. |
| Staff metrics | Measures staff-line thickness and staff space. |
| Staff location | Finds every staff and groups them into systems. |
| Staff erasure | Lifts the staff lines off, keeping the signs that cross them. |
| Segmentation | Splits the remaining ink into candidate signs. |
| Noteheads | Finds filled, hollow and whole noteheads. |
| Stems and beams | Attaches stems, beams and flags to their notes. |
| Ledgers and barlines | Reads ledger lines and every kind of barline. |
| Symbols | Names the other signs: clefs, keys, meters, accidentals, rests, dynamics, articulations, ornaments. |
| Music assembly | Builds the music: bars, voices, pitches, rhythm, ties and slurs, tuplets, repeats, and checks that each bar adds up. |
| Text | Reads the page's words with Vision: title, composer, tempo, expression. |
| Export | MusicXML, compressed MusicXML, MIDI, and the engraved score as PDF or PNG. |

Low-resolution scans, where a staff space is only a few pixels, are marked after the staff metrics and read
again from the grey page itself, where the evidence the thresholded page lost is still there.

Every page of a part is read and joined into one score. A bar whose rhythm does not add up, or that holds a
mark Arioso could not name, is flagged where its ink is, with the reason.

## Corrections

A correction is an instruction, not an edit of pixels. It is anchored to the music it changes, applied again
whenever the page is read again, and kept in a history from which it can be taken back. The scan is never changed.

## Playing

The score becomes a timeline that unfolds repeats, endings and jumps. It plays through recorded instruments, a
sampled piano for the accompaniment, a metronome and a count-in, at any tempo, from any bar, in a loop if wanted.
Perform shows the part in lines that stand still and colours each note as it sounds.

## The interface

One window, from the page to the performance: three lenses on the page (Printed, Compare, Read), a ruler of
the whole part, one tool per kind of sign, an inspector with four places, and Perform. Every size comes from one
scale, so the interface grows and shrinks as one piece. Arioso is in English and French, can be used entirely from
the keyboard, and every control is labelled for VoiceOver.
