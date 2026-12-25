# Notes: Works cited (appendix `works-cited`)

Printed pages 266–268, PDF 292–294. 70 entries (30 + 30 + 10), from the heading WORKS
CITED (PDF 292) to the last entry, Sewall Wright 1925 (PDF 294). Page comments mark where
PDF 292, 293 and 294 begin.

## What was done
- Read the OCR (`./scan pagetext 292 294`), then checked every entry against 300-dpi zooms
  of the page images, for words, italics, quotation marks, accents and punctuation.
- Wrote `source/entries/works-cited.ptx`. `./scan validate` is clean: schema, then
  validation-plus, and every reference has its target.
- No macros added, no figures, no mathematics, no displays.

## Structure: a judgment for the reviewer
The entries are plain paragraphs (`<p xml:id="works-cited-...">`), one per printed entry,
not `biblio` elements in a `references` division. The schema allows `references` in an
`appendix` only after a block, and the page prints nothing before the list. A
`references` division would also print a second heading under "Works cited". Raw
`biblio` would not take `author` in any case. Each paragraph has an id, so the chapters'
author–year citations can be linked to it later if the book decides to do that.

## OCR errors corrected (the page is right)
The OCR misread most small-capital surnames ("Castie", "Cops", "Darwran", "Danwrn",
"Drxry", "Duxtor", "Epprxeron", "Greroutp", "Grszon", "Horrman", "Hunrtineron",
"Wuirnry", "Huxiery", "Jonzs", "Knrsss", "Lancertetp", "Marcu", "Marswatt", "Menpet",
"Moraan", "Brass", "MGLLER", "Parson", "Puato", "Purmy", "Potystivs", "Povtron",
"Povutton", "Tats Rx@an", "Ristry", "Rosson", "Scummpt", "Sreneca", "Rosertson",
"Tacttus", "Tuomson", "WrnGe", "SEwaLt Wricut"). It also misread these: "pp. 32141" (321–41),
"siécles" (siècles), "Tinégalité" (l'inégalité), "iiber" (über), "Briinn" (Brünn),
"Hssays" (Essays), "Mitil." (Mittl.), "lindividu 4 titre" (l'individu à titre),
"Ixxxiii" (lxxxiii), "dialléle" (diallèle).

## Kept as printed (checked on zooms)
- Opening quotation mark with no closing one, set as `<lsq/>`: Bates 1862 and Gerould
  1923 (PDF 292), Stevenson 1920 (PDF 293), Turner 1924 (PDF 294).
- Forel (1900): no title printed; the journal follows on its own indented line (PDF 292).
- "Phil Trans." with no full stop after "Phil" (Fryer 1913, PDF 292).
- "Enploeine" (for Euploeine) and "Hypolimnus" (Poulton 1924, PDF 293); the n is clear on
  the zoom.
- "Chapter, XVII." with the comma (Westermarck 1906, PDF 294).
- "J. G. Fraser" (PDF 292; the author usually spelled it Frazer), "Mittl. Schweiz. Ent. Gesell," with the comma (PDF 292).
- Gerould: "Sex-limited (Sex-controlled)". The hyphen at the line end is kept because the
  compound pairs with "Sex-limited" on the same line.

## Line-end hyphens joined
"Poly-/morphism" → Polymorphism (PDF 292); "Butter-/flies" → Butterflies, "Intel-/ligence"
→ Intelligence (PDF 293); "Diapose-/matic" → Diaposematic (PDF 294, following
"Diaposematism" printed whole on PDF 292 and 293).

## Faint marks (sensible reading kept, comment in the source)
- "H.·H. Risley": a speck between the initials (PDF 293).
- "G. H, Thomson": a comma-like speck after H (PDF 294); read as "G. H.".
- "the·Numerical": a speck between the words (Turner, PDF 294).
- "W.·C. D. Whetham": a speck (PDF 294). A small mark before "Winge" (PDF 294) is ignored.

## Typography
- Small-capital surnames and particles ("A. de Candolle", "Le Comte de Gobineau", "Ray
  Lankester", "Sewall Wright", "A.D.") are set in ordinary case.
- Italic book and journal titles are `pubtitle`. Quoted article titles are `sq`, keeping
  the full stop inside or outside the quote as printed (Bateson 1909 has it outside).
  Italic species names inside article titles are `em` (Papilio polytes, Drosophila,
  Hypolimnus bolina, Lebistes). Page ranges use `ndash`. Apostrophes are U+0027, as
  validation-plus asks.
- "Foundations of the 'Origin of Species'": the inner quotation is `sq` inside `pubtitle`.

## Renumbered divisions
None.

## Conventions to add
- Works cited: each entry is a `p` with `xml:id` `works-cited-<surname>-<year>`, with
  `cdarwin`/`fdarwin`/`ldarwin` for the three Darwins and joined surnames for joint authors
  (`fisher-ford-1928`). Chapters that want to link an author–year citation can use these.
- Small-capital author names in a bibliography are set in ordinary case.
