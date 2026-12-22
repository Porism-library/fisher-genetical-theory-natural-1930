# Notes: ch10, Reproduction in relation to social class

Printed pages 210–227, PDF 236–253. Output: `source/entries/ch10.ptx`.

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
  The chapter is all prose: no mathematics, displays, figures, tables or footnotes.
- Pass 2: prose from the OCR, checked sentence by sentence against the page images;
  italics, quotation marks and section heads set from the images. The structure follows
  ch1 (summary list and epigraph in the chapter's `introduction`, one unnumbered `section`
  per printed heading, a `<!-- page N (PDF M) -->` comment at each printed page).
- Pass 3: `./scan validate` is clean, and every reference has its target.

Display count: 0 on every page; the file has none.

## OCR errors corrected (the page reads correctly)

toclass → to class (PDF 237); wasa → was a (237); Chapter IT → Chapter II (239);
owvriers → *ouvriers* (240); df → of (240, broken o, see below); 3-60 and similar → 3·60
(all decimals); @ priori → *a priori* (249); devcloped → developed (248);
incffective → ineffective (248); stray marks (`_`, `’`, `:`) at line starts are scan noise.

## Kept as printed (checked on the image)

- "4.38" (PDF 243, first line): printed with a baseline full point, unlike every other
  decimal in the chapter (raised point). Kept, with a comment in the source.
- "Huntingdon's" / "Huntingdon" (PDF 246): the book prints it so both times (the author is
  Ellsworth Huntington).
- "Numerous of investigations" (PDF 252, Summary).
- "i. e." with a space (PDF 244).
- "connexion" (PDF 246), "&c." (PDF 247), "per cent." (PDF 247).

## Faint or broken marks

- PDF 240, "a large number of": the o is broken (looks like "ↄf"/"3f"); read as "of", with a
  comment in the source.

## Judgments for the reviewer

1. Epigraph (PDF 236) is a `poem` with `author` "Shakespeare" (small capitals on the page),
   its two lines in `em`, the second indented as printed. ch1 used a `blockquote` with
   `attribution` for its prose epigraphs; a poem fits verse better. (See "Conventions to add".)
2. Line-end hyphens joined following ordinary spelling where the chapter has no mid-line
   form: subsistence, formation, intermarriage (mid-line elsewhere, PDF 236), superimposed
   (237), knowledge (239), schoolmasters (243), overcoming (244), somewhat (248).
   Kept hyphenated at line ends: birth-rates / birth-rate (mid-line form throughout),
   fisherman-crofters (PDF 242), semi-skilled (PDF 252); a compound read as hyphenated.
3. "the next chapter" (PDF 249) is kept as words with `<!-- XREF: ch11 -->`;
   "Chapter II" (PDF 239) with `<!-- XREF: ch2 -->` as the conventions say.
4. The labels (i)–(iv) (PDF 247–250) are kept as words of the paragraphs, not a list:
   each runs over several paragraphs ((iii) and (iv) have continuation paragraphs without
   labels), so a list would misstate where each item ends.
5. "1851–61" (PDF 245) and "35–44" (PDF 246): en dashes on the page, written `<ndash/>`.
6. Foreign words in italic on the page are `em`: *patrons*, *ouvriers*, *employés* (PDF 240),
   *Proletarii* (PDF 248), *a priori* (PDF 249). Book titles are `pubtitle`.
7. Apostrophes are typed as straight `'` (Spencer's, Dunlop's, plasterers', Who's).

## Renumbered divisions

None (all sections are unnumbered in the original).

## Conventions to add

- **Verse epigraph**: a chapter epigraph of verse is a `poem` (`author`, then one `line`
  per printed line, italic as `em`) in the chapter's `introduction`.
- **Decimal point in prose**: the raised point is typed as the character `·` (as ch1
  does), outside `m`.
