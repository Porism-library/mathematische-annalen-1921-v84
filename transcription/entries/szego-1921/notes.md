# Notes: szego-1921

G. Szegö, Über die Randwerte einer analytischen Funktion, printed pp. 232–244, PDF 238–250.

## What was done

- Pass 1: read every page image with both OCR texts (`pagetext` and `pagetext ... library`);
  manifest in `manifest.md`.
- Pass 2: `source/entries/szego-1921.ptx`. Prose from the library OCR (the better of the two
  here), checked line by line against 300-dpi zooms; every formula read from zooms (600–1000
  dpi where dense). Zooms are in `zoom/`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count per page (PDF 238–250): 4, 4, 7, 4, 6, 11, 8, 5, 10, 11, 9, 8, 1. The file
  has the same counts.
- No figures or tables. No macros were added.

## Structure

- Untitled introduction (PDF 238–239), then § 1, § 2, § 3 as sections 1–3.
- The theorems and definitions set in italics without a heading are `theorem` and
  `definition` blocks (12 in all; listed in the manifest). The italic question on PDF 241 and
  the italic phrases in § 3, 1 and 2 (PDF 246) are `em`, not blocks, because they are a
  question and parts of sentences.
- Equations (1)–(4) have `number="yes"`. (4') on PDF 249 is `\tag{4'}`.
- The footnote *) on the title is hung on the first words "Im Laufe" (PDF 238). PreTeXt
  therefore numbers the footnotes 1–21 where the page prints *), 1)–20). The back-references
  "a. a. O. ²)" are `xref`s with the printed number as their text.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 1, 1. Die Bedingung ist notwendig. | 1.1 | szego-1921-section-1-part-1 |
| § 1, 2. Die Bedingung ist hinreichend. | 1.2 | szego-1921-section-1-part-2 |
| § 3, 1. | 3.1 | szego-1921-section-3-part-1 |
| § 3, 2. | 3.2 | szego-1921-section-3-part-2 |
| § 3, 3. | 3.3 | szego-1921-section-3-part-3 |

The text cites the first two as "Abschnitt 1 (2) von § 1" (PDF 247, 248). Those citations are
`xref`s with the printed words as their text.

## Looks wrong in the original (kept as printed, each with an `As printed` comment)

- PDF 245, Parseval formula of § 2: the integrand is printed as `|f(e^{iθ})|^2 dθ`, without
  the factor `e^{iνθ}` that (1) and the right-hand side require.
- PDF 246, § 3, 1: `\lim_{n=\infty} |\sum a_n r^n e^{inθ}|^2 = φ(θ)`. The limit index is
  printed n = ∞, but the expression depends on r. The display above it suggests that r = 1 is meant.
- PDF 240 and 245: the series `|a_0|^2 + |a_1|^2 + … + |a_n|^2 …` has no "+" before its
  final dots. (On PDF 238 and 239 it has one.)
- PDF 248: "gehör" for "gehört" at the end of a line inside the cases display.

## Judgments for the reviewer

- **PDF 248, top display: μ(α).** The letter before "(α) =" is broken and looks like ι
  (zoomed at 800 dpi). The sentence just before defines `\lim μ_n(α) = μ(α)`, and the same
  display in the Hilfssatz of PDF 242 begins with μ, so it is written `\mu(\alpha)`, with a
  comment. The reading changes the formula, so please check it.
- **PDF 243, 244, 245: footnotes 14, 17, 19 "A. a. O. ²)".** The superscript digit is blurred
  in all three. It is read as 2, Fatou's paper (fn 2): fn 17 cites S. 375–376, which lies within
  Fatou's S. 335–400 and outside Jensen's S. 175–193. The other two cite Fatou by name in
  the text. The back-references to fn 1 (fns 11, 13, 20) and fn 7 (fn 10) are clear.
- **PDF 241: the not-equal sign** in "a_0 ≠ 0" is the old plus-like sign with a heavy bar.
  It is written `\neq`, as in the other entries of the book. Context forces it ("Wäre nämlich
  a_ν der erste nicht verschwindende Koeffizient").
- **θ** is the closed theta with a crossbar throughout (zoomed on PDF 238 and 240), so `\theta`.
  The index beside it is Greek ν (`\nu`), per the conventions.
- **PDF 246, last display: "<"** (strict) between the two integrals, read at 800 dpi. Kept.

## Faint or broken marks kept at their sensible reading (comment in the source)

- PDF 238: the left bar before a_0 in the series is faint.
- PDF 239: the left bar before a_1 in the main theorem's series is not printed. It is supplied.
- PDF 240: the 2 of the upper limit 2π in (1) is broken.
- PDF 241: in (2), the third dot of "+ . . . +" looks like a comma. "identisch" has a broken t.
- PDF 242: "ganz" has a broken z.
- PDF 244: the 2 of a_{-2} is broken.
- PDF 245: the closing bar of log|f(e^{iθ}) − c| is faint.
- PDF 246: the sum's upper limit in the last display of § 3, 1 is blurred. It is read as ∞.
- PDF 247: "obigen" has a damaged o.
- PDF 248: the "=" in the second summation index "ν = 0" is missing. The bars around f(α) in
  μ(α) ≧ (1 − r²)|f(α)|² are faint.
- PDF 238, title footnote: the accent on "értékeiröl" is worn. It reads as ö rather than the
  Hungarian ő, and is kept as ö.

## Typographic differences

- Footnote marks printed inside a display (fn 7 and 8 on PDF 240, fn 15 on PDF 243, fn 19
  on PDF 245, fn 20 on PDF 248) are set right after the display, and the punctuation printed
  after the mark follows the footnote.
- PDF 244: Jensen's inequality, printed on one line, is set on two aligned lines so that it
  fits the page. On PDF 248 the display F(z) = … is aligned at its "=" signs as printed.
- "konst." inside formulas is `\text{konst.}`.
- Upright words inside the italic statements ("d. h." on PDF 245) are not marked.

## Conventions to add

- Closed θ in Szegö (PDF 238, 240). This is a case of the existing rule that the theta must be
  checked in each article.
- The footnote on an article's title is hung on the first words of the text. PreTeXt then
  numbers the article's footnotes one higher than the page does.
