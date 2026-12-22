# Notes: Chapter XI, The social selection of fertility (ch11)

PDF pages 254–281, printed pages 228–255. The chapter fills its pages alone: it begins
at the head of PDF 254 and ends partway down PDF 281, which is otherwise blank.

## What was done

- Read the skill's SKILL.md, scans.md and pitfalls.md, and `transcription/conventions.md`;
  followed ch10 (summary list, section ids, page comments) and ch1 (epigraph as
  `blockquote` + `attribution`, `\tfrac12`) for the house style.
- Pass 1: looked at every page image beside the OCR (`./scan pagetext`). Manifest in
  `manifest.md`.
- Pass 2: transcribed the prose from the OCR. I checked every sentence against the page
  image, joined line-end hyphenations and corrected the OCR's errors ("haveseen", "Hugenic",
  "Charles IT", "cqual", "thesc", "recciving", "arc", "thcir", "pedigrce", "gencrally",
  "independentty", "promotionshould", "fertility of.", "test, between" (no comma on the
  page), "jusqu'é", "Vaisance"). I zoomed the two tables, the French quotation and
  the correlation figures on PDF 263.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Count of displays: the chapter has no displayed formulae, figures or footnotes (I checked
  every page). Two tables.

## Structure and markup decisions

- Nine unnumbered sections, ids `ch11-section-…` (list in the manifest). The small-type
  summary list and the Hesiod epigraph are in the chapter's `introduction`.
- Quotations set in small type, indented (Galton PDF 255–256, de Candolle PDF 257, Cobb
  PDF 258) → `blockquote`. Galton's results (i)–(iii) and the paragraph "Now what of the four
  that remain … opposite direction." are one quotation (PDF 255). On PDF 256 Table 11 stands
  inside Galton's quotation. PreTeXt does not allow a `table` in a `blockquote`, so the
  quotation is closed before the table and reopened after it for "I find that among the
  wives of peers …". **Reviewer: check this split.**
- The French quotation (PDF 257) is wrapped in `<foreign xml:lang="fr">` inside its `p`
  (`xml:lang` is not allowed on `p` itself).
- Tables 11 and 12 have no caption beyond the printed label; each is a `table` with an
  empty `title`. The build numbers them 11.1 and 11.2. The printed labels are in comments
  and in the ids `ch11-table-11`, `ch11-table-12`. The column heads are italic on the page,
  so they are `em`. I checked Table 11: both columns sum to 100, and the son totals 208 and
  336 agree with the text that follows.
- Run-in enumerations (i)–(iv) with italic (*a*)–(*d*) (PDF 275), and (1)–(3) (PDF 268), (i)–(ii)
  (PDF 279), are kept in the paragraph as printed, like ch10.
- Inline mathematics, PDF 263 only: ages `10\tfrac12`, `11\tfrac12`; correlations
  `-0{\cdot}154`, `-0{\cdot}058 \pm 0{\cdot}04`, `-0{\cdot}075 \pm 0{\cdot}034`. The
  unsigned probable error "0·023" and the decimals of Table 12 are text with a middle dot,
  as ch10 writes its decimals.
- References to other chapters, by the book's convention: "Chapter IX<!-- XREF: ch9 -->"
  (PDF 259), "Chapter VII<!-- XREF: ch7 -->" (PDF 272). "the last chapter" and "the ninth
  chapter" (PDF 254) are plain words and are not marked.
- `pubtitle`: *The Need for Eugenic Reform*, *Hereditary Genius*, *Extinct Peerages* (in
  Galton's quotation), *Eugenics Review*, *Who's Who* (twice). `em`: *a priori*, *ceteris
  paribus*, *fact* (PDF 263), *tribal* (PDF 273), *pari passu*, *sexual* (PDF 274), the
  species names.
- Single quotation marks → `sq`: 'Simple, adequate and novel', 'social environment',
  'almost a physical necessity' (across PDF 269–270), 'heroic ages' (across PDF 271–272).
- Line-end hyphens: joined where the chapter writes the word whole ("postponement",
  "intermarriage", "intelligence", "reactions", "Europeans", "dependents"). Kept where the
  word is a hyphenated compound: "birth-rate", "death-rate", "thirty-one", "co-operating"
  (the chapter prints "co-operate" mid-line on PDF 276), "Romano-British".

## Looks wrong in the original (kept as printed, with comments)

- PDF 276: "the extraordinary long childhood".
- PDF 281: "*Tetramorium Cespitum*" with a capital C, but "*cespitum*" on PDF 278.
- PDF 269: "Wilfred Blunt's" (the usual spelling is Wilfrid). This is the author's spelling
  and has no comment.

## Faint marks and readers' marks (not transcribed)

- Pencil marks in the margins of PDF 263, 272, 273 and 274 belong to a reader.
- There are specks at line ends: after "are" (PDF 256), after "evolution of" (PDF 272,
  zoomed: not a comma), and after "valuable," (PDF 271). None changes the reading.

## Renumbered divisions

None. The sections are unnumbered in the original.

## Conventions to add

- A quotation set in small type that has a table inside it is split into two `blockquote`s
  around the `table` (PDF 256).
- A foreign-language quotation is wrapped in `<foreign xml:lang="…">` inside its `p`.
- Signed decimals in prose (correlations with ±) are written as math, `-0{\cdot}154`; an
  unsigned decimal standing alone is text with a middle dot, 0·023.

## Nothing unreadable.
