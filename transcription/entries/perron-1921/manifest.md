# Manifest: perron-1921

Oskar Perron, *Über Summengleichungen und Poincarésche Differenzengleichungen*,
Mathematische Annalen 84, printed pages 1–15 (PDF 7–21). Starts at the top of PDF 7; ends
on PDF 21 with "(Eingegangen am 15. 2. 1921.)"; the next entry (hilb-1921) begins on PDF 22.

## 1. Front matter

- Title (PDF 7): "Über Summengleichungen und Poincarésche Differenzengleichungen." (final
  period dropped as a title).
- Byline: "Von Oskar Perron in Heidelberg." → `<author>Oskar Perron</author>`, the
  place kept in a comment.
- Opening paragraph before § 1 → `introduction`.
- Closing line "(Eingegangen am 15. 2. 1921.)" (PDF 21), kept as the last paragraph of § 5.

## 2. Divisions

| printed | title | id | PDF |
|---|---|---|---|
| § 1 | Eine allgemeine Transformation | perron-1921-section-allgemeine-transformation | 7 |
| § 2 | Die homogene Summengleichung mit konstanten Koeffizienten | perron-1921-section-homogene-summengleichung | 9 |
| § 3 | Eine weitere Transformation | perron-1921-section-weitere-transformation | 11 |
| § 4 | Die allgemeine Lösung der Summengleichung | perron-1921-section-allgemeine-loesung | 14 |
| § 5 | Die Poincarésche Differenzengleichung | perron-1921-section-poincaresche-differenzengleichung | 20 |

Sections are numbered 1–5 by PreTeXt, matching the print. No renumbering.

## 3. Numbered items

Theorems (`theorem`, numbered by PreTeXt 1, 2, 3 = printed Satz 1, 2, 3):

| printed | id | PDF |
|---|---|---|
| Satz 1 | perron-1921-theorem-konstante-koeffizienten | 9–10 |
| Satz 2 | perron-1921-theorem-summengleichung | 19 |
| Satz 3 | perron-1921-theorem-poincare | 20 |

No proofs are headed "Beweis": the arguments stay plain paragraphs.

Displays with printed labels, in order of appearance, id `perron-1921-equation-N`:
(1) (2) (3) PDF 7; (4) (5) (5a) (6)(6a) (7) (8) (2a) (3a) PDF 8; (7a) (8a) (1a) PDF 9;
(9) (10) (11) (12) PDF 11; (13)–(21) PDF 12; (22)–(29) PDF 13; (30) PDF 14; (31) (32)
PDF 14; (32a) (32b) (33) (34) (35) PDF 15; (36) (37) (38) (39) PDF 16; (40)–(43) PDF 17;
(44) PDF 18; (45) (46) (47) PDF 20; (48) (49) PDF 21.

Unnumbered displays: PDF 8: f(z), 1/f(z), the identity after (3a) (2 lines). PDF 9: the
c' identity (2 lines), two displays after "so folgt"/"Umstellung", the equation of Satz 1.
PDF 10: F(z), the solutions, substitution, |a_ν| bound, P(z), P/F. PDF 11: five. PDF 12:
one (after (21)). PDF 13: one (top). PDF 14: the system with factors. PDF 15: interval,
x_M..., lim sup ≦ ζ, two lim sups, the estimate (2 lines). PDF 16: estimate (2 lines),
|z_μ| bound, initial values, the K_1, K_2 bounds (2 lines). PDF 17: three (one of 2 lines,
one of 2 lines, one of 3 lines) and 2(...). PDF 18: four plus x_{ν1}..., the matrix
equation, the general solution. PDF 19: general solution, the Satz 2 displays (equation,
4 conditions, F(z), lim sup, form, unknowns). PDF 20: characteristic equation, e-sum,
lim sup, ordering of q. PDF 21: F(z), and five lim sup displays.

## 4. Numbering

Journal volume, `porism.numbering="article"`. (1)–(5) are `number="yes"` (next in the run);
(6)(6a) carries two labels on one display, so it is hand-labelled `\tag*{(6) (6a)}`, and
from there on PreTeXt's counter can no longer match the print: every later label is
written by hand with `\tag{...}`. References to equations are `xref text="custom"`.

## 5. Macros and notation

No new macros. ϑ written `\theta` (book convention, though Perron's glyph is the curly ϑ);
ϱ written `\rho`; ν (index paired with μ) `\nu`; α in § 5 is Greek (fish-shaped, distinct
from the a of §§ 1–4); old "ungleich" sign printed like "+" written `\neq`; ≦ ≧ written
`\leqq` `\geqq`. lim sup with a subscript `\mu=\infty`; roots `\sqrt[\mu]{|c_\mu|}`.

## 6. Bibliography

Footnotes only (6): Horn (Crelle 140, Archiv (3) 26), Perron (Math. Z. 8), von Koch (Proc.
5th ICM 1), Schürer (Ber. sächs. Ges. 70), Perron (Crelle 137, Crelle 136). Kept as
footnote text, journal names as `pubtitle`. No DOIs (no network).

## 7. Figures and tables

None.

## 8. Render risks

`\leqq`, `\geqq` (amssymb); `array` with a vertical rule (PDF 14); `pmatrix`.

## 9. Unreadable

None. Damaged but readable: PDF 10 solutions display (commas broken); PDF 8 "(6)" at the
end of the identity; PDF 20 footnote 6 volume "136" (last digit blotted).

## 10. Looks wrong in the original (kept)

- PDF 20: "Klcssen" for "Klassen".
- PDF 15 (35): "z_μ = |x_μ − y_μ|" without bars round z_μ.
- PDF 16: label "38)" printed without its opening parenthesis (label only).

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None.
