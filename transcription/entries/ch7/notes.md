# Notes: ch7, VII. Mimicry

Printed pages 146-169, PDF 166-195. File: `source/entries/ch7.ptx`.
Text on PDF 166-176 (pp. 146-156) and 183-195 (pp. 157-169); PDF 177-182 are the two
coloured plates bound between pp. 156 and 157.

## What was done

- Pass 1: read the OCR of PDF 166-195 and every page image; manifest in `manifest.md`.
  The chapter is prose: no mathematics, displays, tables or footnotes; two coloured plates.
- Pass 2: prose from the OCR checked against each page image, with zooms wherever a
  reader's pencil marks cover the text (PDF 169, 175, 185, 190) or a letter is doubtful.
  Line-end hyphens closed up except where noted. Page comments at each printed page, and a
  comment for the unnumbered plate leaves.
- Figures: Plate II (PDF 179) cropped to `assets/ch7-figure-1`, Plate I (PDF 181) to
  `assets/ch7-figure-2`, the picture area only (box in points: 28 25 322 522 and
  30 28 330 522); crops checked, nothing cut off. Not redrawn.
- Pass 3: `./scan validate`: clean; every reference has its target.

Display count: 0 on every page; the file has none.

## Structure (judgments for the reviewer)

1. **The opening section has no printed heading** (PDF 166-167). The summary list names it
   "The relation of mimicry theory to the parent theory of Natural Selection", but the
   page goes straight from the epigraph into "There are three respects ...", and the first
   printed heading is "Theories of Bates and Müller" on p. 147. I did not invent a heading:
   the four paragraphs before it are in the chapter's `introduction`, after the summary list
   and the epigraph (blockquote + attribution, as in ch1/ch6). The alternative is a
   `section` titled from the summary list; a reviewer may prefer that for the table of
   contents. Other chapters (ch6, ch10) have a printed heading for their first section.
2. **Plates.** The survey assigns both plates to this entry. They stay where the scan binds
   them, between the paragraphs (iv) (end of p. 156) and (v) (start of p. 157), in scan
   order: the description leaf of Plate II (PDF 178), Plate II (PDF 179), Plate I (PDF 181).
   - Each plate is a `figure` (`ch7-plate-2`, `ch7-plate-1`). PreTeXt numbers them 7.1
     (Plate II) and 7.2 (Plate I); the printed labels "Plate II" / "Plate I" survive only in
     the `Original` comments, since a `figure` cannot carry a printed label. Captions as
     printed (capitals set in sentence case; "Figs." italic as printed), without the label.
   - Plate I is the book's frontispiece (see p. xiii), bound out of place in this copy. If
     the book's editors want it at the front instead, it moves to the front matter.
   - The leaf on PDF 178 (unnumbered) prints the description of Plate II, which is printed
     again on p. xiv (entry `plates-description`). I transcribed it, as it is on my pages, as
     a titled `paragraphs` "Plate II" (`ch7-plate-2-description`); its "Figs. 1-3." etc. are
     small capitals, set in ordinary case. A reviewer may decide to drop it as a duplicate.
   - Descriptions of both plates are mine, from the scan.
3. **Lists.** The situations I-IV with (a)-(c) (PDF 171) and the classes (i)-(v) (PDF
   176, 183) are printed as separate paragraphs beginning with their labels: kept as `p`s
   with the labels as text, not as `ol`.

## References

- "as has been mentioned on page 54" (PDF 166): page 54 (PDF 74) is in ch3; printed words
  kept with `<!-- XREF: page 54 (PDF 74), in ch3 -->`.
- "Chapter I" (PDF 167), "Chapter II" (PDF 176), "Chapter XI" (PDF 188), "Chapter V"
  (PDF 192): printed words + `<!-- XREF: chN -->`, per conventions.
- "Plates I and II" (PDF 183) and "Plate I" / "Plate II" on the leaf (PDF 178): `xref`s
  with `text="custom"` to the two figures.
- "Figs. 6 and 7 of Plate I", "(Fig. 5)" etc. on the leaf name panels of the plates, which
  have no ids: plain text (Plate I is linked).

## Looks wrong in the original (kept as printed; zoomed and confirmed)

- PDF 187: "*Onethocampa processionea*": the capital O is printed (600 dpi); the genus is
  usually Cnethocampa.
- PDF 186: "*Zygaera bucephala*" for the Buff-tip moth (usually Phalera): as printed.
- PDF 171: "II(a)" with an upright a, beside "II(*b*)" and "III(*c*)" italic.
- PDF 186/187: "The Gothic moth, *Mania typica* is" (no comma after the name), kept.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 193: "to him": a speck under the o (OCR "tq").
- PDF 193: "some peculiar features": the final e is broken (OCR "som.").
- PDF 178: "of the Old": the t is damaged (OCR "ihe").
- PDF 175: "fictitious" lies under a reader's pencil mark; legible on a zoom.
- Reader's pencil underlining on PDF 169, 185, 190 and marginal pencil on PDF 185: not
  transcribed; the text beneath read on zooms.

## OCR errors corrected (the page reads correctly)

"Miiller"/"Miillerian" → Müller/Müllerian throughout; "Povx.ton" → Poulton; "affairsobserved"
→ "affairs observed"; "anda" → "and a"; "ina" → "in a"; "aprocess" → "a process";
"Animportant" → "An important"; "scgregation" → "segregation"; "typcs" → "types"; "cach" →
"each"; "morc" → "more"; "modificd" → "modified"; "Boulton, hes" → "Poulton has" (PDF 169,
under pencil); "fotos" → "fictitious"; "tytta" → "tytia"; "trimenti" → "trimenii";
"I1(6)" → "II(b)"; "(6)" → "(b)"; "TIT" → "III"; folio "167" on PDF 183 is printed 157.

## Other details

- ♀ and ♂ (PDF 193, "(3 ♀ : 2 ♂)") are text characters U+2640, U+2642: check that they
  render in the PDF build.
- Epigraph: "are . . . ," printed with spaced dots: `<ellipsis/>`.
- "e. g." (PDF 190) is printed with a space; kept.
- Book titles as `pubtitle`: *Memoir on Mimicry in the Butterflies of Fiji* (PDF 174),
  *Mimicry in Butterflies* (PDF 188).
- Single quotation marks are `sq` (as ch1, ch11).
- The Summary's first paragraph is printed without an indent (as in other chapters).

## Line-end hyphens (judgments)

Closed up as ordinary words, e.g. importance, evolutionary, discontinuous, judgement,
deception, advantageous, gaining, specification, situation, superficial, principal,
tendencies, complexity, satisfactory, opponent, ultimate, resembling, distribution,
independent, disproving, resemblance, appropriate, satisfying, manifest, movement,
particular, theoretical, whereas, necessarily, sometimes, association, development,
constitution, asserted, Marshall's, appearance, saltations, difficulties, Convincing,
possibility, character, modification, grandchildren, abundance, heterozygous, unexampled,
specific, explanation, distastefulness, gregarious, conspicuous, extends.
Hyphen kept (compound words; none occurs elsewhere in the entry unhyphenated):
"sub-species" (PDF 166), "far-reaching" (PDF 172), "self-colour" (PDF 191).
Mid-line hyphens kept as printed: life-histories, co-operate, by-product, food-supply,
Tortoise-shell, Saw-fly, sex-chromosomes, sex-gene, grand-parents, gene-ratio (also
"gene ratio" PDF 193, mid-line), sex-ratio, single-factor, non-mutant, non-mimetic,
male-like, well-investigated; "self education" and "well defined" printed open.

## Renumbered divisions

None. (The plates are figures, not divisions; PreTeXt numbers Plate II as 7.1 and Plate I
as 7.2.)

## Conventions to add

- Unheaded opening text of a chapter (before its first printed heading) goes in the
  chapter's `introduction` after the summary list and epigraph (my choice here; see
  Structure 1).
- Coloured plates: a `figure` per plate, caption as printed without "Plate N.", the label
  in the `Original` comment; references to a plate are `xref text="custom"` with the
  printed words.
