# Notes: ch5, Variation as determined by mutation and selection (continued)

Printed pp. 97-120, PDF 117-140. Whole chapter transcribed into `source/entries/ch5.ptx`, from
the heading on PDF 117 to the end of p. 120 (PDF 140); Chapter VI starts on a new page (PDF 141).

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked against the page images line by line; every formula
  read from zooms (300 dpi, 600 dpi where a glyph was in question). Page comments at every
  printed page start (two fall inside a hyphenated word, at PDF 132 and PDF 140, and are put
  just after the word, saying so).
- Figure 9 cropped from PDF 129 at points (20, 106, 325, 298) as `assets/ch5-figure-1`
  (drawing only; the caption is the `caption`). Description written from the picture.
- Pass 3: `./scan validate` clean, every reference has its target.

## Counts

- 7 unnumbered sections, matching the printed headings; the summary list of section titles
  under the chapter title is an `introduction` paragraph, as in ch4.
- 23 displays, by page: PDF 120: 4, 121: 5 (one with two lines), 122: 2, 125: 1, 126: 8,
  127: 1, 128: 1, 136: 1. The file has 23 `md`.
- 1 figure (Fig. 9 → PreTeXt Figure 5.1), 1 table (Table 6 → PreTeXt's own number), each with
  its printed label in an `Original` comment. No footnotes, no bibliography.

## Looks wrong in the original (kept as printed)

- PDF 125, line 3 from foot: "geuotypes" (turned n) for "genotypes"; confirmed at 600 dpi.
  A reader's pencil circle is drawn round the word.
- PDF 129, line 1: "counterselcction" for "counterselection"; confirmed at 600 dpi.

## Faint marks (sensible reading kept, not questions)

- PDF 126: a small mark in the right margin level with the display
  2(pα+qβ) = (p+q)(α+β)+(p−q)(α−β); read as a speck, no punctuation added (comment in source).
- PDF 133: a speck after "underlying" (OCR read a colon); ignored.

## Judgments for the reviewer

- **α vs a** (PDF 126, 128, 129, 130): the dominance ratio is α : β as in the conventions
  file; at 600 dpi the glyph on PDF 126 has no stem (α). The metrical difference on PDF 127
  ("represented by a", a²/(64(σ²+τ²)), a²/8) has a stem: italic *a*. The selective values
  a, b, c (PDF 120-122) and the regression coefficients a, b, c (PDF 136-137) are italic *a*.
- **Hyphens at line ends**: closed up where the entry prints the word whole (widespread,
  offspring, somewhat, counterselection on PDF 127, etc.); kept for non-mutant, self-fertilization
  and gene-ratio, printed hyphenated mid-line. "counter-selection" at the line end on PDF 139
  kept hyphenated, since the same paragraph prints "counter-selection" mid-line; the entry
  also prints "counterselection" (PDF 128, 130, 131) and "counter selection" (PDF 135), each kept
  as printed. "sixty-three" (PDF 133) kept as a compound numeral.
  "blood-vessels" (PDF 134, line end) has no other instance in the entry; the hyphen is kept
  (the closed form is not a word of the period) — please check.
- **Table 6** (PDF 135) prints only the label "TABLE 6." with no title: `<title/>` is empty.
  The dot leaders after the row labels are omitted; the label "Per cent. abnormal" keeps its
  abbreviation point. "Vertebra number." is italic, set over the six number columns.
- **Page references**: "(p.18)" on PDF 125 points into ch1 (p. 18 = PDF 38), so it is printed
  text with an `XREF` comment. "p. 102" on PDF 130 is an `xref` with custom text to the section
  "Equilibrium involving two factors" (begins on p. 102), which is what the sentence compares.
- **Fig. 9** reference on PDF 128 is an `xref` with custom text "Fig. 9", because PreTeXt numbers
  the figure 5.1.
- The two-line display on PDF 121 (½pq{…} = ½pq(2b−a−c)) is aligned with `\amp` at the left of
  each line; the original hangs the "=" a little to the left of the first line's start.
- Small inline fractions (½, ¼, 1/16, 1/6, 1/8, 1/10) are `\frac`; "1/20" on PDF 139 is printed
  with a solidus in upright figures, and is kept as text.
- Chapter references (II, III, VI) carry `<!-- XREF: chN -->` comments, as the conventions say.

## Renumbered divisions

None: the original's sections are unnumbered.

## Conventions to add

- Table labels: a table printed with only "TABLE N." gets an empty `<title/>`, the label in its
  `Original` comment.
- Hyphenated line ends where the entry prints both the closed and hyphenated forms of a word
  mid-line: follow the form printed nearest (same paragraph or section), with a comment.
