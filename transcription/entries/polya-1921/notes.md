# Notes: polya-1921

Georg Pólya, "Über eine Aufgabe der Wahrscheinlichkeitsrechnung betreffend die Irrfahrt im
Straßennetz", printed pp. 149–160, PDF 155–166. The whole of each page belongs to this entry
(it starts at the head of PDF 155 and ends with "(Eingegangen am 12. 1. 1921.)" on PDF 166).

## What was done

- Pass 1: read every page image with the OCR text (`./scan pagetext 155 166`, and the
  library text for the title page). Manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against the page images; every formula
  read from 300-dpi zooms (600 dpi for single relation signs and labels). Seven numbered
  paragraphs "1."–"7." are sections with empty titles (`polya-1921-article-1` … `-7`), as in
  the other entries of the volume. Page comments at every printed page start.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan; every printed display is an `md`, with two
  exceptions forced by the schema (below).

## Equation numbering

(1)–(12) are numbered by PreTeXt (`number="yes"`), since they are the run 1–12. Everything
after is hand-tagged: (11'), (13₀), (13₂), (14₀), (14₂), (15₀), (15₂), (16), (17), (18),
(13₁), (13₃), (14₁), (14₃), (15₁), (15₃), (16'), (17'), (19). Subscripted labels are written
`\tag{$13_0$}`; references to them are `xref text="custom"` with the label in `<m>(13_0)</m>`
(PreTeXt allows no `sub` in an xref). The subscripts 0–3 match the cases 0)–3) of § 6.
For (2), (5), (6), set on two lines, the number is on the first `mrow`, where the page prints
it. (12) is one display, a brace over two lines, with one number.

The cases 0)–3) of § 6 (PDF 163) are a narrow `dl` titled "0)" … "3)"
(`polya-1921-case-0` … `-3`); each mention of "Fall 0)" etc. links to them.

## Departures forced by PreTeXt

- PDF 157–158, footnote 3: the recursion formula and the four triangular arrays of values of
  4^m P_m(x₁, x₂) are displayed in the original; PreTeXt allows no `md` inside `fn`, so
  they are inline `m` (the formula with `\displaystyle`), with a comment at each. The
  arrays are LaTeX `array`s with the lattice cells that are not printed left empty.
- PDF 157→158: footnote 3 runs over the page; a comment marks the break inside the
  footnote ("Wahr-/scheinlichkeiten").

## Unreadable / supplied

- PDF 159, end of (6): the last differential is cut off at the right margin after "dφ";
  subscript d supplied from (5); any punctuation after it is lost (UNREADABLE comment).
- Inner margin, opening brackets lost: "(2π)^d" in (5) (PDF 158) and (6) (PDF 159); the
  labels "(12)" (PDF 159), "(13₀)", "(13₂)" (PDF 161). Outer margin, PDF 161: the closing
  bracket of "(mod 2)" in (13₂). All supplied.

## Looks wrong in the original (kept as printed, with a comment)

- PDF 162, the second display of § 4 ("Die rechten Seiten … anders schreiben"): the
  denominator is printed "1 − ω₁z − ω₂z² − ω₃z³ + …", the last sign "+" (confirmed on a
  zoom); the first line and (14₀) have "− …". Probably meant "− …".
- PDF 161: "Es ist mit den unter 1 erklärten Bezeichnungen": the P_m are introduced
  under 2. Linked to § 1 as printed. Probably meant "unter 2".
- PDF 158, (4): "2n!" and "n − ν!" without brackets, as printed (no comment needed beyond
  the one in the source).

## Judgments for the reviewer

- PDF 159, (9): the relation is a plain "<" on a 600-dpi zoom, although (8) has ≦ and the
  text says "den absoluten Betrag 1 bzw. ≦ 1". Kept "<".
- PDF 162, labels (14₂), (15₂) and the references (13₂), (14₂), (15₂): the subscripts are
  tiny. Read as 2 from their shape and from the system of PDF 165 (cases 1 and 3 get
  (13₁), (13₃), (14₁), (14₃), (15₁), (15₃), shown clearly there). The OCR read them as
  "1".
- PDF 161, (13₂): the relation before the brace {0, 1} read as ≡ (worn; as in (1) and
  (18)).
- PDF 160: the maximum is printed as a rho with an open, curled tail; written `\varrho`.
- PDF 159–160: the edge of the cubes is "2α" (Greek alpha, clear on a 600-dpi zoom of
  "Kantenlänge 2α"); the integration limits ±α, ±α√n on PDF 160 follow it. The cubes are
  Fraktur W: 𝔚₀, 𝔚_π.
- PDF 160: the limits of each multiple integral stand above and below the dots between the
  integral signs; written with `\overset`/`\underset` on `\cdots`.
- PDF 165, (14₃): the second numerator term read as p̄₂ (tiny subscript); (13₁) prints
  P_{2n−1}(1, 0, 0, …, 0), as transcribed.
- PDF 161: the table π₁ = ω₁, … ends with a row of dots, written as a row of `\cdots`. The
  two formulas with z that follow ("1 + π₁z + …" and "p₁z + …") are one `md` of eight
  lines aligned at "=".

## Faint or broken marks (kept at the sensible reading, comment in the source)

- PDF 161: "m < n." before "schließen einander aus": read as a comma.
- PDF 161: end of the line "p₂ = w₁ω₁ + w₂": a faint mark, read as a comma.
- PDF 164: "in demselben Knotenpunkt. in den Fällen": read as a comma.
- PDF 158: the mark after dφ_d at the end of (5): read as a comma.
- PDF 163 "Knotenpunkt", PDF 165 "Wahrscheinlichkeiten", "ausfällt", PDF 164 "zur",
  PDF 158 "erzeugenden", "bestimmt": letters broken or speckled in the print; the words
  are clear.
- PDF 158, footnote 3: a stray dot below the third array; not transcribed.

## Renumbered divisions

None. The paragraphs "1."–"7." are sections 1–7.

## Conventions to add

- `\varrho` for the rho of this volume (Pólya PDF 160: open, curled tail).
- Fraktur W `\mathfrak{W}` (Pólya PDF 160).
- Barred quantities: `\bar{}` on lower-case letters (π̄, p̄, ω̄, w̄), `\overline{}` on capitals
  (Ω̄, W̄).
- Subscripted hand labels: `\tag{$13_0$}`, referenced by `xref text="custom"` holding
  `<m>(13_0)</m>`.
- A display inside a footnote is inline `m` (with `\displaystyle` where it is a formula),
  with a comment, since `fn` admits no `md`.

## Footnotes

1) PDF 156 (Markoff); 2) PDF 157 (three papers of Pólya); 3) PDF 157–158 (recursion
formula, arrays); 4) PDF 160 (Pólya, Math. Ann. 74); 5) PDF 163 (Cesàro). Titles of books
and journals in `pubtitle`; article titles plain, as other entries do.
