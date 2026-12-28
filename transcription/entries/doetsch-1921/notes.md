# Notes: doetsch-1921

## What was done

- Read job.yml, the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, and finished
  entries (perron, alexandrow, bonnesen) and their reviews for house style.
- Pass 1: the OCR text of PDF 251–257 and every page image; manifest.md written.
- Pass 2: the whole entry in `source/entries/doetsch-1921.ptx`. Prose from the OCR checked
  against zooms; every display read from zooms at 300–600 dpi. 22 displays, which matches the
  count per page (245: 2, 246: 4, 247: 2, 248: 6, 249: 7, 250: 1, 251: 0).
- Figures 1 and 2 cropped (`assets/doetsch-1921-figure-1`, `-2`), not redrawn; the crop edges
  were checked on zooms.
- Pass 3: `./scan validate` is clean, and every reference has a target.

## Structure decisions (please check)

- The articles 1.–6. are `section`s with empty titles (as alexandrow and bonnesen do).
  Nothing renumbered: PreTeXt prints 1–6 as the page does.
- PDF 252: the italic definition of summabel (B, k) is a `definition`. The sentence that
  follows it on the same printed line ("— Die gewöhnliche Borelsche Summabilität …") is a
  paragraph after the block, keeping its dash.
- PDF 253: the italic statement after "Ich behaupte:" is a `claim` (PreTeXt prints
  "Behauptung"). "Ich behaupte:" stays as a short paragraph before it. No "Beweis" is printed,
  so the argument after it is plain paragraphs.
- PDF 256: the bold centred heading "Satz über die Summierbarkeit … Summabilitätspolygons."
  is the `title` of an unnumbered `theorem`, without its full stop. "Beweis." (letterspaced)
  → `proof`. Fig. 2, which is printed beside the proof, is placed between the theorem and the
  proof.
- PDF 252: "Definition" (letterspaced) → `em`.
- The table on PDF 255 ("e^{-x(1-y)} bei y = 1+it den 1-ten Mittelwert 0," and the rows
  below it) is one `md` with an `mrow` for each row. The printed ditto marks are written
  `\text{''}`, and the spacing is done by hand.
- The dotted rows ("= . . . . ." in the integration chain on PDF 255, and the row of dots in
  the table) are `\ldots \ldots …`.
- Page reference "S. 246" (PDF 255) → `xref text="custom"` to the σ^(k) display
  (`doetsch-1921-sigma-k`).
- "l. c. ²)" in footnotes 3, 4, 6 and 7 → "l. c." and an `xref` to footnote 2 with the text
  "2)". The superscript is not kept (PreTeXt has no superscript in text). There is a comment at
  each.
- The dissertation title (fn. 2) is in `<pubtitle>`, since it is a separately published work.
  The article titles (Borel, Phragmén, Doetsch in Math. Zeitschr.) are plain text, and their
  journals are in `<pubtitle>`.
- "Konsistenzsatz C" (fn. 7): the italic C is `<em>C</em>`, since it is a label, not
  mathematics.

## Glyph readings

- ℜ (Fraktur R for the real part, PDF 253, 255) → `\Re`.
- The curly rho on PDF 255 → `\varrho`.
- = with a vertical stroke (PDF 254–256: "y ≠ 1", "t ≠ 0") → `\neq` (scans.md: old sign,
  modern form). Confirmed at 600 dpi on PDF 254.
- ≧ → `\geqq` (conventions). Strict > in "Zahl > 0" (PDF 252) and "r > 1" (PDF 254), read on
  zooms.
- α in "Für α = 0, 1, …" and in the exponents on PDF 254: Greek α. The a in "Strecke Oa",
  "Punkte a", "(a − y)", "y = a" (PDF 256–257): italic a, the same shape as the a in a_0. A
  reviewer may want to compare the two.
- Φ (PDF 252, 254, 256) → `\Phi`.

## Faint or broken marks (kept at the sensible reading)

- PDF 251, the limit display: the variable under "lim" and in e^{-x} is small and blurred. It
  is read as x, as in x^n.
- PDF 253, the first display of § 5: the upper limit of the sum is worn and looks like a small
  "x". It is written ∞, like the other sums (comment in the source).
- PDF 254 and 255: the upper limits of the sums Σ_0^∞ in the Φ(x) chain are small and worn.
  They are read as ∞.
- PDF 255: "dem k-fachen Integral d r Funktion" has a broken e. It is written "der", with a
  comment.
- PDF 256: "uns:re" has a broken e and is written "unsere". "betreffend:n" is written
  "betreffenden". "üter OQ" (the OCR's reading) is "über" on the page.
- PDF 253: "Man verbinde" (OCR "Mar.") reads "Man" on the page.
- PDF 255: a speck under the e of e^{itu} in the first integral is ignored.

## Hyphenation

- "Borel-/summabel" at a line end (PDF 251) is joined as "Borelsummabel", the entry's
  spelling mid-line on PDF 252. A reviewer may prefer "Borel-summabel".
- "Mittag-Leffler-/schen" (PDF 253) → "Mittag-Lefflerschen". The first hyphen is kept, since
  it is printed mid-line.

## Looks wrong in the original

Nothing found in the mathematics or the words; all that differs from the expected text is
broken type (above). The page prints "Konstante" (PDF 256) for the plural, and it is kept as
printed. "Summabilitätspolygon" is spelled throughout as printed.

## Renumbered divisions

None.

## Conventions to add

- The old not-equal sign (= with a vertical stroke) → `\neq`.
- ℜ (Fraktur R for the real part) → `\Re`.
- Ditto marks in a display table → `\text{''}`.

## Unreadable

None.
