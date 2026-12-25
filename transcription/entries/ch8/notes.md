# Notes: ch8, Chapter VIII, "Man and society"

Printed pages 170-187, PDF 196-213. Source file `source/entries/ch8.ptx`; manifest alongside.

## What was done

- Pass 1: read all 18 page images next to the OCR (`./scan pagetext 196 213`); wrote the manifest.
  The chapter is all prose: no displays, figures, tables, footnotes or bibliography.
- Pass 2: prose taken from the OCR and checked against each page image. Doubtful places
  zoomed (PDF 197 "aesthetic", 199 "your conscience is not my conscience", 202 "archaeologists",
  202 "parallel"). Structure: `introduction` (summary list in small type and the epigraph) and
  five unnumbered sections, as ch7 does: `ch8-section-on-man`, `ch8-section-decay-civilizations`,
  `ch8-section-sociological-views`, `ch8-section-insect-communities`, `ch8-section-summary`.
  Page comments at every printed page, 170-187.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Display count: 0 on every page, and 0 in the file.

## OCR errors corrected (the page prints the correct word)

- PDF 196: epigraph "tn their hesitation" is "in" on the page.
- PDF 197: "seeond" is "second"; "[had said thatit" is "I had said that it"; "rationalas" is "rational as".
- PDF 208: "intra-com-/munalelement" is "intra-communal element".
- PDF 209: "bothparties" is "both parties".
- Stray OCR marks ("~", "|", "_", "—", "*", "'", ".") at line ends and margins on PDF 196, 201, 205, 207, 210 and 212 are specks or pencil marks, not text.

## Faint or broken marks, kept at their sensible reading (comment in the source)

- PDF 202: "parallel": the final l is broken (OCR "parallet").
- PDF 204: "middle": the final e is broken.
- PDF 205: "upon": there is a speck over the o.
- PDF 206: "present": the final t is broken.
- PDF 208: "bears them": there is a speck between the words.
- PDF 210: "had indeed taken": there is a mid-height speck after "indeed", read as a speck, not a full stop (the sentence runs on).
- PDF 210: a pencil tick in the left margin is a reader's mark, not transcribed.

## Looks wrong in the original (kept as printed; both confirmed on the image)

- PDF 199 (p. 173): "the importance of the effects achieved by this means sometimes prevent us" has a verb that does not agree with its subject.
- PDF 207 (p. 181): "the principle controlling influence" is probably meant as "principal".

## Judgments for the reviewer

- Line-end hyphens are resolved by the entry's own spellings. Words that the entry prints hyphenated mid-line keep their hyphen: "co-operative", "co-operation", "co-ordinated", "intra-communal", "non-human", "non-parasitic", "self-interest", "well-being", "self-regulatory". One word appears only at a line end: "re-/adjusting" (PDF 212). I joined it as "readjusting".
- PDF 200/201: "pro-/duction" is divided across the page turn. The page comment comes after the joined word.
- Epigraph (PDF 196): "BACON" is set in small capitals and is written "Bacon". "Sphinx or Science" (italic) is the title of Bacon's piece and is marked as `<pubtitle>`. The leading ". . ." is `<ellipsis/>`.
- The opening "THE" (PDF 196) is a small capital, which is typography; it is written "The".
- Single quotation marks (‘youthful’ PDF 205, ‘sentimental’ and ‘high rate of increase’ PDF 211) are `<sq>`.
- The lettered list "(i) ... (ii)" in the Summary (PDF 212) is run into the prose, so it is kept as text, not a list.
- Italic words written as `<em>`: "merely as a structural development" (197), "we" (198), "Drosophila" (200), "terminus a quo" (205), "via" (207, 208 twice).

## Cross-references

- PDF 211: "Chapter II<!-- XREF: ch2 -->", following the conventions file's rule for chapter references.
- PDF 212: "(IX<!-- XREF: ch9 -->)", the following chapter. It could become a live xref to `ch9`.

## Renumbered divisions

None. The sections are unnumbered in print, and PreTeXt numbers them 8.1-8.5.

## Conventions to add

None.
