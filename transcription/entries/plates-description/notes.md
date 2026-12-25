# Notes: plates-description (Description of coloured plates, pp. xiii-xiv, PDF 19-20)

## What was done

- Pass 1: read both pages and the OCR; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry, from the heading on PDF 19 to the end of PDF 20
  (ch1 begins on PDF 21). Prose from the OCR, every line checked against zooms
  (`zoom/p19-*.png`, `zoom/p20-*.png`); every italic word checked. No mathematics, no
  displays (0 on each page), no figures, no footnotes.
- Pass 3: `./scan validate` clean; every reference has its target.

## Structure and references

- Root `preface` kept. Plate I and Plate II are titled `paragraphs`
  (`plates-description-plate-1`, `plates-description-plate-2`); their centred italic
  subheads ("Frontispiece", "All the figures are of the natural size.", "Facing p. 156")
  are italic paragraphs.
- The plates themselves are figures in ch7 (`ch7-plate-1`, `ch7-plate-2`), where the scan
  has them bound. Every "Plate I"/"Plate II" in the text is an `xref text="custom"` to
  those figures; "p. 156" in "Facing p. 156" is an `xref text="custom"` to `ch7-plate-2`
  (the plate faces that page).
- The "Fig. n." references inside the plates (Figs. 2 and 3, Fig. 2A, Fig. 7, ...) stay as
  plain text: the individual figures within a plate have no ids.

## OCR errors corrected (not the printer's)

"Fic." for "Fig." throughout; "T'ragocerus" (Tragocerus); "(I)" for "(1)" (PDF 20, Figs.
1-3: the page prints the digit 1, same glyph as in "1-3"); "14-3, 34" for "1A-3, 3A" (PDF 19,
Fig. 7, line partly lost in OCR: "ee ... ate" is noise for "exceptionally" / "Plate II");
"la-3a" for "1A-3A"; "thé", "and a Acraeinae", "and-—" (pencil marks).

## Hyphenation at line ends

illus-trated → illustrated; butter-fly → butterfly; trans-parent → transparent;
ex-tends → extends (the entry prints these words unbroken elsewhere or nowhere
hyphenated mid-line). "wing-covers", "day-flying", "ground-colour", "brownish-orange"
are hyphenated mid-line and kept.

## Typography

- Labels "Fig." / "Figs." and the letters of 2A, 1A-3A, 3A are small capitals; written
  "Fig." and lower-case "2a", "1a", "3a", matching ch7's copy of the Plate II text (PDF 178).
- PDF 20 has a reader's pencil marks (underlining and side lines on the Plate II text and
  closing paragraph); not transcribed (comment in the file).

## What looks wrong in the original (kept as printed)

- PDF 20, last paragraph: "on Plate II, the Danainae (Fig. 5)" — the Danaine butterfly is
  Fig. 4 (*Danaida tytia*); Fig. 5 is its mimic *Papilio agestor*. Confirmed on the zoom;
  kept, with a comment.

## For the reviewer

- PDF 20: the p. xiv description of Plate II differs from ch7's copy (PDF 178) in one
  respect: ch7's leaf adds "All the figures are of the natural size" under Plate II; p. xiv
  does not. Both transcribed as their pages print them.
- PDF 19, Fig. 7: "Figs. 1, 1A–3, 3A on Plate II" — the label run is as printed.

## Renumbered divisions

None.

## Conventions to add

- Small-capital letters in plate figure labels (2A, 1A–3A) are written lower case
  (2a, 1a–3a), as ch7 already does.
