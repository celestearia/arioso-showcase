# How well Arioso reads

Measured on 10 December 2026 on one Mac (Apple silicon), with the build of Arioso shown in this repository.

## An engraved score: Fauré, Piano Quintet No. 2

**The pages.** Gabriel Fauré, Piano Quintet No. 2 in C minor, Op. 115, in the edition transcribed by OpenScore
volunteers and released under CC0 (<https://musescore.com/score/4043121>). The PDF was printed from that edition's
MusicXML with MuseScore Studio 4.7.6. The test takes 129 pages: the first 20 pages of the full score, then every page
of the five parts.

**The truth.** The same MusicXML, split page by page. Every voice counts.

**The readers.**
- *Arioso from the PDF's drawing.* An engraved PDF carries its music as vector shapes, and Arioso reads them
  directly. Audiveris has no such path, so this row is not a comparison: it shows what a born-digital PDF gives.
- *Arioso from the pixels.* Each page rendered at 300 dpi grey and read as a scan would be.
- *Audiveris 5.11*, the open-source reference in optical music recognition
  (<https://github.com/Audiveris/audiveris>), run as its released application in batch mode (transcribe and
  export) on a PNG of those same 300-dpi pixels, with its default settings. Only its MusicXML output was used,
  scored exactly as Arioso's.

**The score.** For each page and each staff, the reading is aligned with the truth, sign by sign: a note counts as
right when its pitch and its duration are right; rests, barlines, ties and chords count too. A missed or extra
staff shifts everything below it, so a page read with the wrong staves loses most of its score.

| Pages | Pages | Signs | Arioso, PDF | Arioso, pixels | Audiveris, pixels |
| --- | ---: | ---: | ---: | ---: | ---: |
| Full score, pp. 5–24 | 20 | 4,326 | 99.8 % | 97.5 % | 83.8 % |
| Violin, first file | 15 | 4,554 | 99.9 % | 98.5 % | 92.8 % |
| Violin, second file | 15 | 4,102 | 100.0 % | 99.1 % | 95.9 % |
| Viola | 16 | 4,227 | 99.9 % | 98.6 % | 93.2 % |
| Cello | 14 | 3,891 | 99.9 % | 97.2 % | 88.2 % |
| Piano | 49 | 15,135 | 99.5 % | 96.9 % | 90.4 % |
| **All** | **129** | **36,235** | **99.7 %** | **97.6 %** | **90.6 %** |

**Time per page**, one page at a time:

| Reader | Seconds per page |
| --- | ---: |
| Arioso, PDF, music only | 0.01 |
| Arioso, pixels, music only | 0.46 |
| Arioso, pixels, music and the page's words | 2.30 |
| Audiveris 5.11, pixels, music and words | 9 to 13 |

Audiveris's time depends on how it is run: about 13 s for a page on its own, about 9 s a page once a batch is under
way, its start-up shared.

**What to keep in mind.**
- Page by page on the pixels, Arioso reads better on 92 pages, Audiveris on 32, with 5 ties.
- Audiveris split two full-score pages (15 and 16) into nine and eight parts instead of the quintet's five,
  and the strict score counts those pages as lost. Without them, its full score reads at **98.5 %** against Arioso's
  97.4 %, better on 11 of those 18 pages: on a clean full score, when it finds the staves, Audiveris is the more
  accurate reader.
- This is one cleanly engraved piece, printed by a computer. It is not a photograph, a worn page or a
  hand-copied part, and Audiveris reads many more kinds of scores than this test covers.
- The page's words (title, tempo, expression) are not scored.

Thank you to Hervé Bitteur and the Audiveris contributors, and to the OpenScore volunteers.

## A worn, low-resolution scan

**The pages.** Cyrille Rose, *26 études choisies dans les œuvres de F. Mazas et Kreutzer*, first edition, Paris:
Buffet Crampon / P. Goumas et Cie, [1879], as scanned by the Bibliothèque nationale de France and published on IMSLP
(<https://imslp.org/wiki/26_Etudes_for_Clarinet_Solo_(Rose,_Cyrille)>). Each page is one JPEG 1024 pixels wide, so
a staff space is about six pixels and a stem is often less than one. Thresholding loses most stems, and lifting the
staff lines takes a third of each sign with them.

**How Arioso reads it.** A page whose scan has fewer than ten pixels to a staff space is marked, and its notes,
stems, beams and barlines are read from the grey page itself; the key, the meter, the accidentals, the dots and the
rests are matched against blurred Bravura glyphs; where two readings of a bar are close, the meter decides.

**The truth.** Transcribed from the page image, as printed (not yet checked against the print by a musician): pages 1–3 in full,
and a blind sample of systems on pages 12, 21 and 26 transcribed before any reading of them was looked at.

| Pages | Notes | Right in pitch and duration |
| --- | ---: | ---: |
| Pages 1–3 | 917 | **88.2 %** (809) |
| Blind sample, pages 12, 21, 26 | 253 | **78.7 %** (199) |

Before this reading was written, Arioso had 18.8 % of pages 1–3 right.

Over all 30 pages of music, **51.0 %** of bars (659 of 1,293) add up to their meter. This is a rough guide with no
truth behind it, and it is harsh on dense pages, where one wrong beam spoils a whole bar.

**Still wrong:** sixteenth rests under beams, trills, grace notes and staccato dots on some pages, and some beams
counted twice. A bar that does not add up is flagged on the page for the player to check; a wrong note in a bar
that does add up is not, which is why the reading is shown against the page.

<sub>Images of this scan in this repository: Source gallica.bnf.fr / BnF.</sub>
