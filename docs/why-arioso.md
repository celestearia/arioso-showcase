# Why Arioso

## How it started

Arioso began as one step of another project: a clarinet practice tool I was building, which needed the pieces it
teaches as music it could play along with. Most of those pieces exist only as printed pages and scans, so they had
to be read first.

Audiveris is the open-source reference for reading printed music, and my first plan was to build on it, with an
adapter between it and my app. It is a remarkable piece of open work, and it does what it sets out to do: it turns
a page into a transcription, a file to be finished in a notation editor.

My tool needed something else: a page turned into music that can be played straight away, inside a Mac app, from
the worn scans a clarinettist really works with. An adapter would have brought a second program and its aims into
an app built for other ones, and the reading would still have ended at a file. So Arioso has an engine of its own,
written for that purpose, and Audiveris remains the reference I measure it against.

## What I needed

**To practise, not to transcribe.** I wanted to open a part and play with it straight away: hear it, slow it down,
loop the bars that need it, play along with an accompaniment, and then perform it. Reading the page is where Arioso
starts, not where it ends.

**A reader for worn parts.** The parts I play are old editions and IMSLP scans: grey pages, thin stems, a staff
space of a few pixels. A reader for those has to cope with them, and it has to be honest about what it could not
read. So Arioso never hides the page: it shows its reading under each printed line and points at the bars it is
unsure of, with the reason, so that I always know where to look.

**One calm Mac app.** No Java, no separate editor, no round trip between programs. A page is read in a couple of
seconds, everything stays on the Mac, and the interface is meant to be as quiet as a printed page.

**And a beginning.** Arioso is the core of a larger set of tools I want to build for musicians. A score that has
been read, checked and corrected once should be usable everywhere a musician needs it.

— Aria Celeste
