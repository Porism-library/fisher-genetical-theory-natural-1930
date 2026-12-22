# Notes: Chapter IV, Variation as determined by mutation and selection

Printed pp. 70-96, PDF 90-116. File: `source/entries/ch4.ptx`.

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against the page images; every display
  read from zooms (300-600 dpi), box positions taken from `./scan lines`. Line-end
  hyphens joined (dimorphic, notation, coefficient(s), proportional, genotypic, ...);
  "cross-pollinated" and "one-hundredfold" keep their hyphen (compounds; the latter is
  hyphenated mid-line). Running heads, folios and signature marks (3653, L, M, N) left out.
- Three figures cropped (`assets/ch4-figure-1..3`, = Figs. 6, 7, 8), with captions and
  descriptions. Four tables (Tables 2-5) transcribed; every value read on a zoom and the
  difference columns checked by arithmetic (all agree to the last digit's rounding).
- Pass 3: `./scan validate` is clean; every reference has its target.
- Counts: 3 sections, 77 displays (per-page counts in the manifest, matched against the
  file), 4 tables, 3 figures, no footnotes, no macros added.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 97, p. 77: "of the order if 1,000,000" ("if" for "of").
- PDF 111, p. 91, Table 5: the row for 10⁸ reads 38·6; the formula 2(γ + log 2n) + 0·200645
  gives 39·6 (every other row agrees with the formula).
- PDF 112, p. 92: "(y = cosec θ)(A/2an + Be^{-2an cos θ})": the equals sign is inside the
  first bracket on the page.
- PDF 105, p. 85: the recurrence's last term is printed "1/(720 v³)" with no subscript ν
  on v (the preceding term has v_ν).
- PDF 108, p. 88: "increases from o to π": an italic letter o, not the figure 0 of
  "from 0 to 1" on the next line. Kept as <m>o</m>; a reviewer may prefer 0.
- PDF 110, p. 90: "apart from a finite discrepancy in the terminal frequencies, and
  frequencies will be given by ..." (the "and" as printed).
- PDF 96, Table 2: the entry 0·9847 (row 127) is printed with a low full point "0.9847",
  all others with the raised point; transcribed with the raised point, comment in the file.

## Judgments for the reviewer

- PDF 90: the summary list runs on into Chapter V's section titles after "Chapter V."; kept
  whole in Chapter IV's introduction, as printed. "Chapter V" there carries an XREF comment.
- PDF 90: the epigraph's two verse lines are two `p` in a `blockquote` (line break kept),
  attribution "Sophocles." in ordinary case (small capitals on the page).
- "or" / "and" printed in the left margin beside a display (PDF 95, 96, 99, 106, 110, 112)
  are prose between two separate displays, not text inside the display.
- PDF 99: the three substitutions "e^{x-1} for x", "e^{e^t-1} for e^t", "e^t-1 for t" are
  three displays with "or" between them; "for" written `\text{ for }`.
- PDF 99, 109, 110: consecutive aligned display lines (the μ′ relations; the three lines
  after "whence"; φ(u) = ... / = ...) are one `md` with `mrow`s aligned at "=".
- PDF 105, p. 85: "u_o = 0": the subscript is a small round o; read as zero (u_0).
- PDF 106, p. 86: "p = r/2n" with an upright r on this page only; written italic r.
- PDF 104: a broken mark after "3/2n, ....." read as a semicolon (comment in file).
- PDF 98: a speck after "will" in "will be allowed" (the OCR's comma) is not a comma.
- PDF 99: a dot below the exponent in μ_p = p!(n/2)^{p-1} is taken as a speck.
- ν vs v (conventions): every ν and v was settled on zooms; notably PDF 106,
  "½ν = v − ⅙ log v − c′" has ν on the left and v twice on the right, as printed; the
  function written u_ν, v_ν; "f(ν)", "F(ν) = f(ν+k)" are ν on PDF 105.
- PDF 113: final exponent of e^{-4anp} read as p (agrees with the preceding formula with q = 1 − p).
- Small built-up fractions in the text and in displays where printed at text size (½) are
  `\tfrac12`; full-size display fractions `\frac{1}{2}`.
- Long rows of dots in displays (". . . . . . .") are `\dots\dots`; short ones `\dots`; in
  prose "0, 1, 2 . . ." uses `<ellipsis/>`.
- Tables 3 and 4: the leader dots after the row labels ("1 . .") are not transcribed. The
  italic captions are table titles without their final period. Tables 2 and 5 have empty
  titles. Table 2's spanning heads "Number of Generations." and "Difference." are put in
  the second header row (PreTeXt has no row span).
- Prose decimals and table entries use the character ·; mathematics uses `{\cdot}`.
- Tables and figures keep their printed numbers (Table 2-5, Fig. 6-8) as the custom text
  of their xrefs and in the Original comments; PreTeXt numbers them within the chapter.
- Fig. 8 is printed inside the sentence "the following table shows / the number of
  factors"; it is placed after Table 5, before "Fig. 8 shows ...".

## Renumbered divisions

None (three unnumbered sections).

## Conventions to add

- Marginal "or"/"and" between display lines: prose between separate `md`s.
- Leader dots after table row labels: dropped (ch3 kept them in Table 1; the book may want
  one rule).
- Printed table/figure numbers: xref with `text="custom"` and the printed label.

## Unreadable

Nothing.
