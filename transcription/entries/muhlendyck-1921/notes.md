# Notes: muhlendyck-1921

O. Mühlendyck, Über eine Beziehung zwischen dreidimensionalen Somenmannigfaltigkeiten und
Vektorfeldern. Printed pages 228–231, PDF 234–237. The whole article, from its heading
(top of PDF 234) to the date line (PDF 237); the next entry (szego-1921) begins on PDF 238.

## What was done

- Pass 1: read the four pages, image and both text layers; manifest in `manifest.md`.
- Pass 2: prose from the Tesseract text checked against zooms of every paragraph; all
  mathematics read from zooms (300–1200 dpi). Line-end hyphens joined ("Verhält-nisse",
  "Schiebungs-größe", "orts-gebundenen", "quellen-freien" and so on); the entry prints no
  such word hyphenated mid-line.
- Pass 3: `./scan validate` clean, every reference has its target.

Structure: no divisions; the chapter holds paragraphs directly. Equations (1)–(12) are
numbered consecutively, `number="yes"`. Four unnumbered displays (the P/Q formulas, the
four-row determinant, the row of dots after it, the divergence formula). The italic
statement "Man kann die Somen so ... zugeordnet werden" (PDF 236) is printed without a
heading and is marked up as a `theorem` (standing rule). Two footnotes, `-fn-1`, `-fn-2`.
Byline "Von O. Mühlendyck in Daaden (Rheinland)." → `<author>`, the byline kept in a comment.

Displays per page, source = scan: PDF 234: 3; PDF 235: 5; PDF 236: 4; PDF 237: 4.

## Not settled (for the reviewer)

1. **PDF 236, (9):** the exponent of α₀ in the three numerators α₀^?(α₀β_i − β₀α_i). At this
   scan's resolution the superscript cannot be told between 2 and 3, even at 1200–2400 dpi.
   The library text layer reads 3 in the first two lines; Tesseract reads nothing useful.
   Written **2**, with an `UNREADABLE` comment: under 2 the map is homogeneous of degree 0 in
   the eight homogeneous soma coordinates (numerator of degree 4, denominator of degree 4),
   which it must be to be well defined. With α₀ = 1, as in (10)–(12), the exponent makes no
   difference, so the rest of the article does not settle it. If a better copy shows 3, the
   change is in the three numerators of (9) only.

## Judgments

- **PDF 234, (1):** the sign at the end of the second line looks like a heavy "+": the old
  not-equal sign, written `\neq` as in the other entries (baule, bessel-hagen, hilb, perron).
- **PDF 234, footnote 1:** year read **1913**; the last digit is worn (Tesseract read 1918,
  the library's text 1913). "Math." has a broken a on the page (OCR "Muth."/"Mnth.").
- **PDF 234:** "2dθ", "dH/dθ": the closed θ with a crossbar, so `\theta` (the conventions
  ask for each article's theta to be read from its shape).
- **PDF 235, 237:** subscripts 2 and 3 look much alike in this font at this scan (e.g. P₂₃,
  Q₂₃ read as "28" by OCR; the denominators α₂, α₃ in (11) and the divergence formula).
  Read as 2 and 3 in the places the order of the terms gives (P₂₃ as the representative of
  the cyclic family, ∂β₂/∂α₂ and ∂β₃/∂α₃, α₂∂β₀/∂α₂ and α₃∂β₀/∂α₃).
- **PDF 235:** all α's (in the sums, the short determinants |β ∂α/∂u ...| and the
  derivatives) are α; the derivative numerators use a slightly different-looking α of the
  same face.
- **PDF 235:** rows of dots ("· · · ·") under the P/Q formulas and under the four-row
  determinant are written as `\ldots` runs; their length is not reproduced exactly.
- **PDF 236, (9):** the mark after the first line shows only a raised dot, at the height of
  the second line's comma, with its tail worn: read as a comma (comment in the source).
- **PDF 237:** a speck between "mittleren" and "Steigung" in the last paragraph (OCR
  "mittleren.Steigung"); not transcribed, noted in a comment.
- The whole article prints its mathematics in bold; not reproduced (typography).
- "Somen M₃" without a hyphen on PDF 235 kept as printed (elsewhere "Somen-M₃").

## Looks wrong in the original (kept as printed)

- **PDF 237, line 2:** "damit unser Beweis vereinfacht wird, Wir setzen": a comma before a
  capitalised new sentence; a full stop is meant. Confirmed on the zoom. Comment
  `As printed` in the source.

## Renumbered divisions

None.

## Conventions to add

- The old not-equal sign is already handled the same way in several entries (`\neq`); the
  conventions file could state it once for the whole book.

## Cross-references

Only to the entry's own equations ((2), (6)–(12)), as `xref`s with the printed label. No
references to other entries. Cited works: <pubtitle>Sitzungsber. der Berl. Math. Ges.</pubtitle>
(footnote 1), <pubtitle>Geometrie der Dynamen</pubtitle> (footnote 2).
