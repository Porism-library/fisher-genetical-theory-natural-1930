# Notes: Preface (PDF 13–16, printed [vii]–x)

## What was done
- Read the OCR text (`./scan pagetext 13 16`) against each page image. Zoomed every place where pencil marks or OCR trouble might hide the text.
- Transcribed the whole preface into `source/entries/preface.ptx`: eight paragraphs, the Eddington quotation as a `blockquote`, the signature, and the place and date. Each printed page start has a page comment: [vii] (PDF 13), viii (PDF 14), ix (PDF 15), x (PDF 16).
- `./scan validate`: clean, and every reference has its target.

## OCR errors corrected (the page prints the right word)
- PDF 13: "ifS" → "its"; "learn. / in ce" (under pencil underlining) → "learn-/ing or experience", read on the zoom.
- PDF 14: "penetics" → "genetics" (under pencil underlining).
- PDF 15: "can be‘based, ‘and" → "can be based, and" (a pencil word is written above "based"); "Sin / po tow" → "In the future, ... / to flow"; stray "}" after "importance." is a pencil mark.
- PDF 16: "Asa" → "As a".

## Looks wrong in the original (kept as printed)
- PDF 16: "mimimize" (for "minimize"). Confirmed on the zoom.

## Judgments for the reviewer
- PDF 14→15: the paragraph after the Eddington quotation, "For a mathematician ...", begins flush left. I read it as the continuation of the paragraph that leads into the quotation. Because a `p` cannot contain the `blockquote`, it is a new `p` element, and a comment records that it is a continuation.
- PDF 15: "The most serious difficulty ..." begins flush left, after a full line ending "minus one.", so it is not a new paragraph. A pencil mark stands in the margin there. Kept in the same paragraph, with a comment.
- PDF 15: "Even the word possibilities" is printed in roman, not italic (checked on the zoom), so it has no `em`.
- PDF 16: "R. A. F." (set flush right) and "ROTHAMSTED, *June* 1929." are written as two plain paragraphs. The small capitals of ROTHAMSTED and of the opening word NATURAL (drop capital, PDF 13) are typography, written in ordinary case.
- The single quotes in the original (<sq>known</sq> on PDF 13, and the Eddington quotation) are written as `<sq>`.
- Chapter references (Chapter IV, V, VIII, PDF 16) follow the conventions file: printed words plus `<!-- XREF: chN -->`.
- The reader's pencil marks (underlining on PDF 13–14; marginal strokes, brackets and a "20" on PDF 15–16) are not transcribed. Comments say they are there.

## Renumbered divisions
- None.

## Conventions to add
- None needed. A possible one: a preface's closing initials and place/date as plain paragraphs (small capitals in ordinary case), so that other front matter is written the same way.
