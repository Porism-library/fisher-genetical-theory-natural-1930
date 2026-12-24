# Notes: Chapter II, The fundamental theorem of natural selection (ch2)

Printed pages 22–47, PDF 42–67. Model claude-opus-5-5, skill pdf-to-pretext 21ef988.

## What was done

- Pass 1: read every page image (PDF 42–67) beside `./scan pagetext`; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch2.ptx`: an introduction (summary list, two epigraphs), ten
  sections, one theorem, two figures, 19 `md` displays plus one display formula in the caption of
  Fig. 3 (20 in all, which matches the count on the pages: PDF 43: 1, 45: 1, 46: 1, 47: 1,
  49: 1, 50: 2, 54: 4, 55: 3, 56: 1, 59: 1, 60: 1, 62: 2, 63: 1). Prose from the OCR checked
  against the page images. All mathematics was read on zooms, and every a/α was read glyph by
  glyph at 270–600 dpi. There is a page comment at each of the 26 printed pages.
- Pass 3: `./scan validate`: clean, and every reference has its target.
- No macros added. Figures cropped: `assets/ch2-figure-1` (Fig. 2, PDF 48, box 26 88 324 286 pt)
  and `assets/ch2-figure-2` (Fig. 3, PDF 60, box 30 105 322 172 pt). I checked both crops by eye:
  no caption or text slivers.

## Unreadable (damage in this scanned copy): settled from another copy

**Settled 2026-12-24.** Every hidden word below was read on the page images of another copy of the
1930 printing, whose lines break in the same places: Internet Archive in.ernet.dli.2015.221869,
[p. 35](https://archive.org/details/in.ernet.dli.2015.221869/page/n58) and
[p. 36](https://archive.org/details/in.ernet.dli.2015.221869/page/n59). They are "total increase
in fitness,"; "total change of fit-"; "fitness due"; "variance of"; "of fitness, when measured";
"error due to random"; "where". The two entries below are the original notes.

- **PDF 55 (p. 35), top right.** A folded corner of p. 37 lies over the line ends of the first
  five text lines: the scan shows p. 37's words ("not a little instruc-", "ition among the",
  "ltimately be", "ve should", "ces—", "t;") and its page number "37" in p. 35's running head.
  Hidden: the rest of "and, taking all factors into consideration, the tota…" (before the Σ
  display); "the total cha…" (the next line begins "ness Wdt"); "the rate of increase in
  fitne…"; "exactly equal to the genetic varianc…". The line "fitness W which the population
  exhibits. We may consequently state" looks complete. I transcribed only the visible letters,
  with an `UNREADABLE` comment at each gap. Probable readings, from the sense, **not** from the
  page: "total [increase in fitness]", "total cha[nge in fit]ness", "fitne[ss due]", "varianc[e
  in]". Someone should check these against another copy.
- **PDF 56 (p. 36), top left.** A folded corner of p. 34 covers the start of the first two text
  lines and of the line after the display (the scan shows p. 34's "the offspring.",
  "substitution", "average e", "of th"). Visible: "…asured over one generation, will have a
  standard", "…dom survival equal to", "…here T is the time of a generation". Probably "[in
  fitness, me]asured", "[error due to ran]dom", "[w]here". Kept as visible, with `UNREADABLE`
  comments. The display 1/T √(W/2n) appears complete.

## Looks wrong in the original (kept as printed)

- PDF 62–63: the solution of dM/dt + M/C = W − D is printed M = (W − D)/C + Ae^{−t/C}, and its
  steady value M = (W − D)/C. The equation gives C(W − D). Zoomed: the page prints a fraction
  over C both times. There is a comment in the source.

## Judgments for the reviewer

1. **a / α** (PDF 51–55). I read each glyph by shape, following the conventions' rule (italic a
   has a stem and a foot; α is round, with no stem). On the page, **a is the average excess and
   α the average effect**: "If a is the magnitude of the average excess of any factor, and α the
   magnitude of the average effect" (PDF 51); "represented by a, similarly the average effect …
   by α" (PDF 54); d/dt log(p/q) = a; αdp = pqaα dt; Σ(αdp) = Σ(pqaα)dt = W dt. The conventions
   file's description says "α (average excess) and a (average effect)". That gets the meanings
   the wrong way round, although its LaTeX rule (`a, \alpha` by shape) is right. See "Conventions
   to add".
2. **v_o** (PDF 49, 50, three times): the subscript is a small italic letter o, not the upright
   figure 0 of the integral limits on PDF 45–46. I transcribed it as `v_o`, as printed.
3. **The theorem** (PDF 55) is an italic paragraph with no heading. Under the standing rule it is
   a `theorem` (`ch2-theorem-fundamental`), and PreTeXt prints "Theorem 2.1".
4. **Fig. 3's caption** ends with a formula set on its own line. A `caption` admits no `md`
   (I tried it and the schema refused it), so the formula is an inline `<m>` with
   `\displaystyle` at the end of the caption.
5. **Figures** are printed inside paragraphs (Fig. 2 after "as judged from", PDF 48; Fig. 3 after
   "the selection favouring", PDF 60). Each `figure` follows its paragraph, with a comment where
   the figure is printed. In the captions, "Fig. 2." and "Fig. 3." are dropped, and PreTeXt
   numbers the figures 2.1 and 2.2. Fig. 2's caption has a title line and a small-type paragraph,
   and both are kept in one caption. The text's "Fig. 2" and "Fig. 3" are `xref`s with the
   printed words.
6. **Epigraphs** follow ch1: each is a `blockquote` with an `attribution` in the
   `introduction`, and the names in small capitals are set in ordinary case. Huxley's epigraph is
   all italic, including 'inexact', which is `<sq><em>inexact</em></sq>`.
7. **Summary heading** (PDF 66) is set flush left, where the other section heads are centred. I
   treated this as typography: it is an ordinary section.
8. **The numbered differences (1)–(5)** (PDF 57) are run into the paragraph and kept as words of
   it, not as a list.
9. **(—p), (—pa)** (PDF 52): the minus is printed as a long dash. I wrote it as a minus sign.
10. **Pencil marks in this copy** (not transcribed): lines through PDF 47 ("relatives; as a",
    "mankind a", "of all as in the services": no comma after "mankind", confirmed at 300 dpi),
    underlining on PDF 54 (under α) and PDF 56 ("second law of thermo-dynamics"), and a mark in
    the margin of PDF 66.
11. **Spaced punctuation** (space before ; : ?) is dropped, as in ch1.

## Line-end hyphens

Joined: mortality, notation, concerned, interpretation, according, biological, reproduction,
population, expectation, mankind, generations, capacity, Commonwealth, anticipate, individual,
heterozygotes, substitution, generation, genotypes, circumstances, whatever, proportion, negative,
deviations, contributions, mathematical, thermodynamics, consequently, existence, environment,
evolutionary, translation, environments, improvement, displacements, increasing, probability,
adjustment, mechanisms, becoming, deterioration, disadvantage, throughout, therefore (italic,
PDF 63), comparatively, programme, determinations, Moreover, situation, effecting, adaptation,
particular, instructive, corresponding, heterozygote.

Kept with the hyphen: "text-books" (PDF 42; the line ends after "text-", and the entry has no
other instance, so I kept it as the compound form of the period; a reviewer may wish to check),
and "birth- and death-rates" (PDF 48 caption; "death-" ends a line, and the hyphen is kept
because the paired form "birth- and" requires it). Hyphenated mid-line as printed:
life-history, newly-born, co-operate, sex-linked, three-quarters, contra-distinction, one-tenth,
well-defined, well-directed, over-population, growth-rate. "life history" is printed without a
hyphen once, mid-line (PDF 45), and is kept that way.

## Faint marks kept at their sensible reading

- PDF 45: "this system. For": a speck beside the period, read as a period.
- PDF 49: "a people by no means" is printed with almost no space ("peopleby"), read as two words.
- PDF 43: "gives the" has a stray mark after "the" at the line end, ignored.

## Renumbered divisions

None. The sections are unnumbered in print, and PreTeXt numbers them 2.1–2.10.

## References

- There are no references to other chapters, and no page references. The only internal
  references are Fig. 2 and Fig. 3 (`xref`).

## Conventions to add

- **a / α wording**: the rule's prose should say that in Ch. II **a is the average excess and α
  the average effect** (PDF 51, 54), not the reverse. The LaTeX choice is unchanged.
- **Mixed fractions in prose**: `<m>1\tfrac14</m>`, `<m>18\tfrac12</m>`, `<m>\tfrac12</m>`, as
  ch11 writes `10\tfrac12`.
- **Minus printed as a long dash inside brackets**, as in (—p): write `-`.
- **A display formula in a caption**: inline `<m>\displaystyle …</m>`, since `caption` admits no
  `md`.
