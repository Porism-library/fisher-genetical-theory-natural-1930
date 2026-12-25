# Notes: ch9, IX. The inheritance of human fertility

Printed pages 188–209, PDF 214–235. The chapter fills its pages alone: it opens at the top
of PDF 214 and ends on PDF 235, with ch10 beginning on PDF 236.

## What was done

- Pass 1: read every page image beside the OCR text (`./scan pagetext 214 235`); manifest in
  `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against the page images; every table
  read on a zoom (Tables 7, 9) or the page image (Tables 8, 10). Tables 7, 8 and 9 add up:
  the frequencies of Table 7 sum to 10,276 and Table 8's to 2322; Table 9's cases sum to
  1000, and its bracketed group 32 / 206 / 6·44 agrees with the rows 12–15. The two figures
  are cropped from the scan (`assets/ch9-figure-1`, `-2`) and not redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure

- Summary list of section titles and the Shakespeare epigraph go in the `introduction`, as a
  `p` and a `poem` (the same markup as ch10).
- Six unnumbered sections, ids `ch9-section-variability`, `-mental-moral`,
  `-direct-evidence`, `-conscience`, `-analogies`, `-summary`.
- Tables 7, 8, 9 and 10 (`ch9-table-7` …) and Figs. 10, 11 (`ch9-figure-10`, `-11`; images
  `ch9-figure-1`, `-2`). PreTeXt numbers them 9.x; the printed numbers are in the `Original`
  comments and in the text of each reference.
- One footnote (`ch9-fn-1`, PDF 224).
- No displayed formulas on any page (display count 0 = 0). One inline formula,
  `(0{\cdot}2096)^2 \div 0{\cdot}1123`, PDF 224.

## Judgments for the reviewer

- **The facts (i), (ii), (iii)** (PDF 229–231) are an `ol` with `marker="(i)"` inside the
  paragraph that introduces them. Item (ii) holds the Gibbon quotation (a `blockquote`, small
  type in the original) and the paragraph after it, which the page sets flush as a
  continuation of (ii), not a new paragraph. Item (iii) runs to the end of the section on PDF 231.
- **Table 9's braces** (PDF 221): the rows for 12–15 are bracketed in three columns, with
  totals 32, 206, 6·44 beside the braces. PreTeXt has no brace or row span, so each brace is a
  right-hand rule on its four cells and the total is in an added column on the row for 13
  (the page sets it between 13 and 14). Explained in a comment.
- **Tables 7 and 8's foot line** ("Frequency total 10,276." / "Frequency total 2322", the
  second without a full stop as printed) is a last row spanning all columns.
- **Table 10** (PDF 232): leader dots after the row labels are not transcribed.
- **Figures placed after the paragraph**: Fig. 10 and Fig. 11 are printed inside a sentence
  (PDF 222, 223); each follows its paragraph here, with a comment where it stood.
- **References**: Chapter IV, II, XI and "the next chapter" carry `<!-- XREF: chN -->` per the
  conventions. "The diagram in Chapter II" (PDF 220): "diagram" is an `xref` to
  `ch2-figure-reproductive-value` (Fig. 2 of ch2, the reproductive value of women by age), plus
  the XREF comment on "Chapter II". "The end of the last chapter" (PDF 234): `<!-- XREF: ch8,
  the end of the chapter -->`. "The calculations of the last section" (PDF 225): an `xref` to
  `ch9-section-direct-evidence`.
- Quotations in single quotes (Pliny, PDF 219; 'First Homage', PDF 227; Polybius,
  PDF 228–229) are `<sq>`.
- B.C. and A.D. are small capitals on the page; they are written as plain capitals.

## Faint marks (kept at their sensible reading, with a comment)

- PDF 215: a speck between "aged" and "46" (OCR "aged-46"); read as "aged 46".
- PDF 233: a speck beside the comma after "modification" (OCR read a semicolon); read as a comma.

## Hyphenation at line ends

Joined following the entry's own usage where it has one: "misapprehension" (PDF 229; printed
solid on PDF 227), "broad-minded" (PDF 229; printed hyphenated mid-line on PDF 230). With no
other instance in the entry, ordinary words were joined: "undifferentiated" (PDF 215),
"unrestricted" (PDF 220), "prevention" (PDF 218), "unexpressed" (PDF 230), etc. Kept as printed
mid-line: "self denial" (PDF 217, open), "counter suggestion" (PDF 223, open), "view-point"
(PDF 231), "counter-selection", "long-civilized" (PDF 234), "long civilized" (PDF 227).

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 228: "opprobium" (for opprobrium). Comment in the file.
- PDF 234: "ninteenth" (for nineteenth). Comment in the file.
- PDF 221: "from 2·97 from families of 1, to 6·44 for families of 12 or more": "from … from" as
  printed (not marked; a reading, not clearly a misprint).
- PDF 224: the regression on the grandmother is given as 0·1065, while the calculation a
  paragraph later divides by 0·1123 (the correlation, presumably); both are as printed and
  need not be inconsistent.

## Unreadable

Nothing.

## Renumbered divisions

None (all sections unnumbered).

## Conventions to add

- Bracketed (braced) groups of rows in a table: a right-hand `minor` rule on the cells the brace
  joins, the group's figure in an added column on a middle row, with a comment.
- A numbered list of paragraphs labelled (i), (ii), (iii) in the text: an `ol marker="(i)"`
  inside the introducing paragraph, each `li` holding its `p`s (and a block quotation where
  one falls within an item).
