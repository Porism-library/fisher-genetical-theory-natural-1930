# Notes: Chapter III, The evolution of dominance (ch3)

Printed pages 48-69, PDF 68-89. Source: `source/entries/ch3.ptx`.

## What was done

- Pass 1: read every page image (PDF 68-89) beside the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed the whole chapter from the heading "III / THE EVOLUTION OF DOMINANCE"
  (PDF 68) to the end of the Summary (PDF 89, whose remainder is blank). Prose from the OCR,
  checked sentence by sentence against the page images; damaged passages and every formula
  read on zooms (`zoom/`). Page comments for pp. 48-69.
- Structure follows ch2: the summary list of section titles and the epigraph in the
  chapter's `introduction` (epigraph as `blockquote` + `attribution`, author's small capitals
  in ordinary case), then seven unnumbered sections.
- Figures cropped (not redrawn): Fig. 4 → `assets/ch3-figure-1` (PDF 83, box 22 98 330 172 pt),
  Fig. 5 → `assets/ch3-figure-2` (PDF 84, box 38 97 318 165 pt). Crop boxes checked on zooms
  of the same area: frames, tick labels and axis titles all inside.
- Pass 3: `./scan validate` clean; every reference has its target.

## Counts

- Sections: 7. Table: 1 (Table 1). Figures: 2 (Figs. 4, 5). Footnotes: none.
- Displays: p. 57 (PDF 77) 1; p. 58 (PDF 78) 4; no other page has one. The file has 5 `md`.
- Cross-references: `xref` to the two figures ("Fig. 4", "Fig. 5", `text="custom"`).
  Chapter references as the conventions file says: `Chapter I<!-- XREF: ch1 -->`,
  `Chapter IV<!-- XREF: ch4 -->`, `Chapter II<!-- XREF: ch2 -->`, and "the previous
  chapter<!-- XREF: ch2 -->" (p. 67, PDF 87).

## Damaged text (kept at the only sensible reading, comments in the source)

The scan has worn or obscured letters, never a lost word:

- PDF 68, p. 48: "drawn to the subject": "to" worn.
- PDF 70, p. 50: "mutant" (line 2 and 4), "selection" (line 5): worn type.
- PDF 71, p. 51: ends of the first five lines partly obscured ("especially", "rare defect",
  "genealogical", "almost always available", "collation").
- PDF 72, p. 52: a mark across the starts of lines 3-6: "so common", "no great tragedy",
  "that is, the Intermediates" (the comma and "th" are covered), "and are much valued".
- PDF 73, p. 53: right-hand ends of lines 1-8 displaced/broken ("combinations", "allelomorphs",
  "numbers", "pigment", "white", "hetero-zygous", "indistinguishable in depth").
- PDF 74, p. 54: first ten lines broken at the left ("genetic", "enable", "in organization",
  "almost always", "differences", "Selection", "while", "especially", "interest"). After
  "This circumstance" no comma is visible where the page is broken; none is supplied
  ("This circumstance which has been felt ...").  Reviewer may check.
- PDF 75, p. 55: a speck before "thus" ("and ·thus shows") read as nothing.

The library's own text layer (`library.txt`) is damaged in the same places and was no help.

## Looks wrong in the original (kept as printed)

- "the heterozygoted" (p. 57, PDF 77), confirmed on a zoom (`zoom/p77-hetd.png`).

## Judgments for the reviewer

- (a), (b), (c), (d) on p. 49 (PDF 69) and (a, b, d) on p. 50 (PDF 70): italic letters in
  upright parentheses, set as `(<em>a</em>)`, not mathematics.
- Factors A and B on p. 54 (PDF 74): italic capitals, set as `<m>A</m>`, `<m>B</m>`.
- Table 1 (PDF 71): row labels keep the leader dot ("Autosomal .") as printed; column heads
  italic, each with its period; the two-line head "Completely / Dominant." is one cell.
  `<title/>` empty, as ch11 does for its tables (no caption beyond the label).
- "If v is ½" (p. 57): the fraction set as `\frac{1}{2}` in math.
- Decimal 0·99 in prose "if v is 0·99" (p. 59, PDF 79) written with the character ·; in
  "v = 0·99" (p. 57) as `0{\cdot}99` in math, per the survey's notation.
- Figure descriptions give approximate values read off the curves; check them if the
  figures are redrawn.
- Fig. 4 and Fig. 5 are printed inside paragraphs (p. 63 after "path towards", p. 64 after
  "mutations in"); each figure follows its paragraph (comment in source), as ch2 does.
- Line-end hyphens resolved: "pro-bable" → probable, "know-ledge" → knowledge (both printed
  whole mid-line in the chapter), "self-fertilization", "sex-linked" kept hyphenated
  (hyphenated mid-line elsewhere), "out-standing" → outstanding, "in-numerable" → innumerable,
  "incident-ally" → incidentally.
- Reader's pencil marks on PDF 86 (around the page number and the paragraph start) are not
  transcribed.

## Renumbered divisions

None renumbered with a label: the sections are unnumbered in the original; PreTeXt numbers
them 3.1-3.7. Table 1 becomes Table 3.1; Fig. 4 and Fig. 5 become Figures 3.1 and 3.2
(`ch3-figure-handicap`, `ch3-figure-trajectories`); the text's references to them are
`xref`s with the printed words.

## Conventions to add

- Small italic letters labelling alternatives in prose ((a), (b) ...) as `<em>` inside
  upright parentheses (PDF 69, 70).
- Genetic factor letters (A, B) as `<m>` (PDF 74).
