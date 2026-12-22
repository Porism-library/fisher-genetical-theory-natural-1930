# Notes: Chapter I, The nature of inheritance (ch1)

Printed pages 1–21, PDF 21–41. Model claude-opus-5-5, skill pdf-to-pretext 21ef988.

## What was done

- Pass 1: read every page image (PDF 21–41) beside `./scan pagetext`; manifest in
  `manifest.md`.
- Pass 2: wrote `source/entries/ch1.ptx`: an introduction (summary list and the two epigraphs),
  eight sections, eight block quotations (Darwin's letters and essays), the list (a)–(f), and
  Fig. 1. Prose from the OCR checked line by line against the page images; every italic word
  was taken from the images (the OCR does not mark italics); the mathematics (all inline) was
  read on zooms. Page comments `<!-- page N (PDF M) -->` at each printed page's start.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added to `main.ptx`.

## Structure and markup choices (for the reviewer)

1. **Epigraphs** (PDF 21). The schema in use refuses `epigraph` in a chapter, in its
   introduction, and before it (three placements tried). Each epigraph is therefore a
   `blockquote` with an `attribution`, inside the `introduction`, after the summary list, in the
   page's order. The epigraphs are printed in italic with a few words in roman ("extremely",
   "not", "very" in Darwin's; nothing in Bateson's): the italic runs are `<em>`, the roman words
   plain. The names in small capitals (DARWIN, W. BATESON) are in ordinary case.
2. **Summary list** under the chapter title (small type, PDF 21): one `p` in the
   `introduction`, the titles separated by their full stops as printed. Its "particulate ?"
   space before "?" is dropped as typography (also in the section title, PDF 37, and in the
   text's "inheritance ?" and "change ?").
3. **Section titles** unnumbered in print; PreTeXt numbers them 1.1–1.8.
4. **List (a)–(f)** (PDF 22): `ol marker="(a)"`. Item (a) has
   `xml:id="ch1-item-blending-uniformity"`; the text's "the first step (a)" (PDF 23) is an `xref`
   with `text="custom"` printing "(a)". The print sets the letter in italic.
5. **(A)–(D)** (PDF 32–33) and the run-in **(i), (ii)** are kept as words of their paragraphs,
   not lists: the four classes are separated by a paragraph that is not one of them
   ("Both these two suggested means…").
6. **Quoted passages** from Darwin (small type, indented): `blockquote`. The 1844 passage
   (PDF 25–26) has two paragraphs, as printed.
7. **Fig. 1** (PDF 35) is printed inside a paragraph (after "measured by the"); the `figure` is
   placed after that paragraph, with a comment at the printed position. Caption copied without
   "Fig. 1."; PreTeXt numbers it Figure 1.1. The crop still carries a reader's pencil marks (a
   dashed line at 150, a cross and a vertical stroke at 100 grams, small strokes between the
   points); the description says they are not the book's. Redrawing is for the later job.
8. **Chapter references**: "Chapter IV" (twice, PDF 30) and "Chapter II" (PDF 39) are `xref`s to
   `ch4` and `ch2` with `text="custom"` and the printed words. "Chapter XXII of *Variation*" is
   Darwin's book, not a cross-reference. No page references to this book occur.
9. **Book titles** are `pubtitle`: *More Letters*, *Origin*, *Variation of Animals and Plants*,
   *Variation*, *Foundations*, *Life and Letters*, *Geographie Botanique* (printed without an
   accent, PDF 27). Latin and emphasis italics are `em`: *reasons*, *evidence* (PDF 23),
   *chance* (23, in a quotation), *without selection* (25), *amount* (27), *a priori* (28),
   *frequency* (35), *limen*, *receptaculum seminis*, *receptaculum* (36), *Drosophila* (38, 39).
10. **Quotation marks**: the book's single quotes are `sq`, double quotes inside them `q`.
11. **Opening small capitals** "THAT Charles Darwin" (PDF 21) in ordinary case.

## Line-end hyphens

Joined: consequences, inheritance, variation, continually, conditions, permanent, evidence,
subject, Foundations, demolished, uniformity, mutations, correlation, blending, variability,
generation, conceive, hypothetical, adaptations, variability, repeatedly, generations,
assumptions, determined, heterozygotes, homozygotes, combination, probably, breeding,
important, consideration, production, interpretations, immediately, themselves, additional,
mechanism, organism, interaction, evolutionary, occurring, continuous, manifesting, momentum,
inappreciable, suppression, herself, measurements, controlling, conspicuousness, postulate,
physiological.
Kept hyphenated: "ten-thousandth" (PDF 30; the entry prints "one-thousandth" mid-line, PDF 25),
"well-established" (PDF 38; the hyphen after "well" is mid-line), "self-fertilized" (PDF 38;
line-end hyphen after "self", kept as the compound's usual form; the entry has no mid-line
instance, so a reviewer may wish to check).

## Faint marks kept at their sensible reading

- PDF 23: "it may be useful": "may be" is set very close, almost as one word; read as two.
- PDF 29: the comma after "q²" in "p² : 2pq : q², and thus" is partly under a reader's pencil
  mark; kept.
- PDF 36: "small mutations. There": a speck above the period makes it look like a colon to the
  OCR; it is a period.
- PDF 40: "physio-/logical": no hyphen is visible at the line end; joined as "physiological".

## Looks wrong in the original (kept as printed)

- PDF 31: "and each such survival add something to the store" — "add", not "adds"; the line
  ends flush with the margin and no letter is lost. Kept, with a comment.
- PDF 24: Fisher's quotation of Darwin, "except by the chance of two individuals characterized by
  same peculiarities happening to marry", differs from his own block quotation on PDF 23 ("two
  characterized by same peculiarity"). Both kept as printed.

## Reader's marks

Pencil underlining, brackets and marginal strokes on PDF 21, 22, 23, 24, 25, 28, 29, 30, 31,
37, 39, 40 (an asterisk in a circle by PDF 31; a cross by "Summary" on PDF 40); struck-through
words on PDF 22 "(a)" and PDF 29 ("resembles a", "remote ancestor", "for the ancestral").
None is transcribed; every word under them was read on a zoom.

## Conventions to add

- Chapter epigraphs: `blockquote` with `attribution` at the end of the chapter's
  `introduction`, after the summary list, since the schema refuses `epigraph` there; italic
  runs `em`, roman words inside them plain, small-capital names in ordinary case.
- The chapter's summary list of section titles: one `p`, first in the `introduction`.
- The space printed before "?" (and ";" and ":") is dropped as typography.
- Chapter references "Chapter IV": `<xref ref="ch4" text="custom">Chapter IV</xref>`.

## Renumbered divisions

None (sections are unnumbered in print).

## Other

- A stray scratch file `transcription/entries/ch1/zoom/intro-draft.txt` was written while
  working; it holds one line and may be deleted.
- No display mathematics on any page of the chapter (count 0 on each page; the file has 0).
