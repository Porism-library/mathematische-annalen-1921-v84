# Manifest: hilb-1921-2

Emil Hilb, "Lineare Differentialgleichungen unendlich hoher Ordnung mit ganzen rationalen
Koeffizienten. (3. Mitteilung.)", Math. Ann. 84, printed pp. 43–52, PDF 49–58.

## 1. Front matter

- Title (PDF 49), printed with full stops: "… Koeffizienten. (3. Mitteilung.)"; stored without them.
- Byline: "Von Emil Hilb in Würzburg." → `<author>Emil Hilb</author>`, comment with the printed byline.
- No abstract, date, keywords. Closing line "(Eingegangen am 19. 4. 21.)" (PDF 58), kept as a final paragraph.

## 2. Divisions

| printed | PreTeXt | id |
|---|---|---|
| (untitled opening, PDF 49–50) | `introduction` | — |
| § 1. Spezielle Gleichungssysteme. (PDF 50) | section 1 | `hilb-1921-2-paragraph-1` |
| § 2. Anwendung auf lineare Differentialgleichungen unendlich hoher Ordnung. (PDF 54) | section 2 | `hilb-1921-2-paragraph-2` |

Section numbers agree with the printed § numbers; nothing renumbered.

## 3. Numbered items

Theorem-like blocks (one counter, `blocks level="1"`, article numbering):

| printed | page | class | id | PreTeXt number |
|---|---|---|---|---|
| (unlabelled italic statement "Ist (2) … Klasse q.") | PDF 50 | theorem | `hilb-1921-2-satz-einleitung` | 1 |
| Satz 1. | PDF 53 | theorem | `hilb-1921-2-satz-1` | 2 |
| Satz 2. | PDF 53 | theorem | `hilb-1921-2-satz-2` | 3 |

The printed numbers of Satz 1 and 2 cannot be kept because the unlabelled theorem takes the
first number (numbering.md: PreTeXt wins). References "Satz 2" keep the printed words as custom xref text.

Equations: (1), (1a), (2)–(42), one run through the article. (1a) is hand-tagged `\tag{1a}`;
all others `number="yes"`, ids `hilb-1921-2-eq-N`, `hilb-1921-2-eq-1a`. Multi-line numbered
displays (32), (34): number on the first `mrow`.

Unnumbered displays: limsup in the theorem (PDF 50); E-sum (PDF 55); L(φ(z)) definition and
adjoint equation (PDF 56); G-sum (PDF 57).

Display count per page: 49: 2; 50: 6; 51: 9; 52: 6; 53: 3; 54: 5; 55: 2; 56: 8; 57: 3; 58: 4 (total 48).

Footnotes: 3 (PDF 49 "¹)", PDF 53 "¹)", PDF 54 "²)"), ids `hilb-1921-2-fn-1..3`.

## 4. Numbering

Book's publication file unchanged (blocks level 1, equations level 1; article numbering).

## 5. Macros and notation

No new macros. `\varlimsup` (as in hilb-1921) for the overlined lim; `\leqq`, `\geqq` per
conventions; `\neq` for the old ≠ printed as "+" with a vertical stroke (a_1 ≠ 0, i ≠ l, f(x) ≠ 0);
`\varphi`; `\vartheta` in (16) (curly theta); `\mathrm{A}` for the upright capital A (the reciprocal
of A_{μ+n}, PDF 52–53) beside italic A; `\Gamma`, `\Phi` italic capitals written plainly.

## 6. Bibliography

None; citations in footnotes: H. v. Koch (Arkiv för Mat., Astr. och Fys. 15), Perron (Math. Ann. 84, S. 1 = perron-1921).

## 7. Figures

None.

## 8. Render risks

None beyond `\varlimsup` (amsmath, MathJax supports it).

## 9. Unreadable

Nothing unreadable. Damaged spots: "Sp?zielle" (PDF 50), "erlaubt? ?ysteme" (PDF 50, white spot), "verschwind?" (PDF 56), the minus in f^{(j-1)} (PDF 54, (26)), the 0 of "f(x) ≡ 0" (PDF 57).

## 10. Looks wrong in the original

- (12) PDF 51: x_i y_k on the middle term; product of (11) and (10) gives x_i y_l.
- "Gleichungssytems" PDF 55 (for Gleichungssystems).
- (42) PDF 58: no "+ … +" between H_{k2}ξ_2 and H_{ks}ξ_s, unlike (38).
- PDF 56: "dφ(z)/dz + zφ(z) − F_{0,s}φ(z) = φ_1(z)" with φ, where φ_0 is meant (author's notation; noted, no comment).

## 11. Judgments

See notes.md.
