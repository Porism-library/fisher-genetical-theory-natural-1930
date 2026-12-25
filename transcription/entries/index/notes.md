# Notes: Index (entry `index`, printed pp. 269–272, PDF 295–298)

## What was done
- Pass 1: read the OCR (`./scan pagetext 295 298`) and each page image; manifest written.
- Pass 2: every column of every page read at 300 dpi (zooms p295a–d, p296a–d,
  p297a–d, p298a–d) and the OCR corrected against the image; doubtful letters at
  600 dpi. Written to `source/entries/index.ptx`.
- Pass 3: `./scan validate` — clean, every reference has its target.

## Markup
- One unbulleted list (`<ul marker="">`) per letter group, each inside a `<p>`
  with id `index-a` … `index-z` (no Q, X groups in print). Each index entry is one `li`.
  Run-over lines in print are joined.
- Latin names italic in print → `<em>`. Authorities ("Fab.", "Hew.", "Butler") roman, as printed.
- Book titles printed roman in single quotes → `<pubtitle>` with no quote marks:
  'Contributions to the study of Variation' (PDF 295), 'Darwinism' (295),
  'Descent of Man' (295), 'Foundations of the Origin of Species' (296),
  'Hereditary genius' (296), 'Need for Eugenic Reform' (297), 'Origin of species' (297),
  'Selective Fertilization' (298), 'Variation of Animals and Plants under Domestication' (298),
  'Who's Who' (298). **Reviewer check:** this follows the standing rule (book titles are
  `pubtitle`) but drops the printed quotes and prints the titles italic; the alternative
  is `<sq>`. 'Darwinism' (Wallace's book, p. 134) and 'Selective Fertilization'
  (D. F. Jones's book, p. 129) are taken to be book titles from context ("probably").
- The printer's imprint at the foot of PDF 298 kept as a last paragraph, in capitals
  (it is set in small capitals). The pencilled library marks below it ("O", "76",
  "527") are not transcribed.

## Locators (reviewer check)
- Every bare number in the index is a page of the original (roman: preface; arabic:
  chapters). There are over a thousand of them; they are kept as plain printed text,
  without an `<!-- XREF -->` comment each, since the page map (`survey.yml`) turns any
  of them into a PDF page mechanically, and a comment on each would bury the list. A head
  comment in the file says so. If the linking script wants them, it can add links from
  the page map; say so if per-locator comments are wanted.
- Chapter references: "Chap. II/III/VI/VII", "Chaps. VIII–XII", "Chaps. IX, X" carry
  `<!-- XREF: chN -->` per the conventions file (no live xrefs into other entries).
- "Plate I"/"Plate II" carry `<!-- XREF: ch7, Plate I -->` (the plates are bound in
  ch7's PDF range, per survey; Plate I is the frontispiece, described in
  plates-description).

## Broken marks, read at their sensible reading (comment in the file)
- PDF 296 "Gcrminal selection", "Linkagc", "Maizc": an e printed without its hairline
  crossbar (600-dpi zooms p296germ3, p296link, p296lm); transcribed Germinal, Linkage, Maize.
- PDF 295 "Correlation, 4, 17, 33, 198": a speck above the comma after 33 makes it look
  like a semicolon; read as a comma.
- Specks elsewhere ignored: "Climate, changes" (295), "Butler" (297), "law of" (298),
  "Hereditary" (296).

## OCR errors corrected (not misprints)
Arabs 243 (OCR 248); Drosophila 53 (OCR 538); Pericopis phyleis (OCR phylets);
Oenothera (OCR Ocenothera); Normal (OCR Norma!); Plate II (OCR "Plate IT");
'Foundations…', 3, 6 (OCR "Oy G8"); 'Contributions to the study of Variation' (OCR garbled);
U.S.A. (OCR US.A.).

## Looks wrong in the original, kept as printed
- PDF 295: "Bacon." with no page number.
- PDF 296: "Lankester, Ray" before "Lamarck".
- PDF 297: "Onethocampa processionea" (O confirmed at 600 dpi, same glyph as Oenothera).
- PDF 297: "Scotland" before "Schmidt".
- PDF 298: "Toy breeds, 116" with no full stop.

## Renumbered divisions
None.

## Conventions to add
- Book titles printed in single quotes (index and elsewhere): `<pubtitle>` without `<sq>`
  — or the reviewers' other choice; the book should do one thing.
- An index is marked up as one `<ul marker="">` per letter group, locators as plain text.
