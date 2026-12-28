# Manifest: jung-1921

Heinrich W. E. Jung, *Singuläre Punkte ebener algebraischer Kurven*, Math. Ann. 84,
printed pages 161–201 (PDF 167–207). German. The whole of each of these pages belongs to
the entry: it begins at the head of PDF 167 and ends with the date line on PDF 207. The next
article (baule-1921) begins on a new page, PDF 208.

## 1. Front matter

- Title (PDF 167): "Singuläre Punkte ebener algebraischer Kurven." (final stop dropped).
- Byline: "Von Heinrich W. E. Jung in Halle a. d. S." → `<author>Heinrich W. E. Jung</author>`.
- No abstract, keywords or subject codes.
- At the end (PDF 207): "Halle a. d. S., Mai 1921." and "(Eingegangen am 15. 5. 1921.)",
  kept as two closing paragraphs, as the other entries do.

## 2. Divisions

| printed | PreTeXt | xml:id | PDF |
|---|---|---|---|
| Einleitung (unnumbered) | `introduction` (no title allowed; heading in a comment) | — | 167 |
| 1. Der Körper T der rationalen Funktionen von x, y. Primteiler erster Art | section 1 | jung-1921-section-1 | 168 |
| 2. Primteiler zweiter Art | section 2 | jung-1921-section-2 | 169 |
| 3. Andere Definition der Stellen des Körpers T | section 3 | jung-1921-section-3 | 172 |
| 4. Kurven | section 4 | jung-1921-section-4 | 175 |
| 5. Kurvenklassen. Die kanonische Kurvenklasse | section 5 | jung-1921-section-5 | 177 |
| 6. Zahl der Schnittpunkte zweier Divisoren oder zweier Kurven | section 6 | jung-1921-section-6 | 179 |
| 7. Zusammenhang zwischen der Schnittpunktzahl zweier Divisoren und der zweier Kurven | section 7 | jung-1921-section-7 | 184 |
| 8. Über die Zahlen (𝔅_k, 𝔅_l) | section 8 | jung-1921-section-8 | 185 |
| 9. Über die Kurven 𝔅_i | section 9 | jung-1921-section-9 | 190 |
| 10. Die Transformation von a und b in Einheitssysteme | section 10 | jung-1921-section-10 | 195 |
| 11. Kurvenscharen | section 11 | jung-1921-section-11 | 199 |
| 12. Singuläre Punkte | section 12 | jung-1921-section-12 | 205 |

The text cites them as "Nr. 1" … "Nr. 10": each such reference is an `xref text="custom"`
to the section. PreTeXt's numbers match the printed ones (no renumbering).

## 3. Numbered items

- Displays (1)–(168), one run through the whole article, each `md number="yes"`, id
  `jung-1921-eq-N`, with `<!-- Original: (N) -->`. (64) is printed "64)" without its opening
  parenthesis (PDF 187).
- Unnumbered displays: many, kept as `md` without number.
- Italic statements without heading, marked up as `theorem` (standing rule):
  - jung-1921-theorem-stellen (PDF 173), contains (9)
  - jung-1921-theorem-kanonische-klasse (PDF 183)
  - jung-1921-theorem-dritte-kurve (PDF 189), cited later as "des Satzes" (PDF 192)
  - jung-1921-theorem-anordnung (PDF 189)
  - jung-1921-theorem-reihenfolge (PDF 193), contains (91)
  - jung-1921-theorem-darstellung (PDF 204), contains (147)
  - jung-1921-theorem-umkehrung (PDF 204)
  - jung-1921-theorem-wurzeln (PDF 206), contains (162), (163)
- Shorter italic sentences inside paragraphs (a definition, a result in a sentence) are
  `em`.
- Footnotes: 2 (PDF 167, 168): jung-1921-fn-1, jung-1921-fn-2.
- No figures, no tables.

## 4. Numbering

Journal volume, `porism.numbering="article"`: each display keeps its printed number via
`number="yes"`, as the run (1)…(168) is unbroken.

## 5. Macros and notation

No new macros. Notation:
- Fraktur: 𝔅 `\mathfrak{B}` (Primteiler zweiter Art / curves), 𝔓 `\mathfrak{P}`,
  𝔔 `\mathfrak{Q}`, 𝔎 `\mathfrak{K}` (canonical curve), 𝔄 `\mathfrak{A}`, lower-case
  𝔡 `\mathfrak{d}` (𝔡_P), 𝔭 `\mathfrak{p}`, 𝔮 `\mathfrak{q}`, 𝔤 `\mathfrak{g}` (𝔤_0(τ), PDF 207).
- Eichfunktion: an upright sans-serif-looking B, distinct from italic B and Fraktur 𝔅:
  `\mathsf{B}`.
- ϱ (curly rho) `\varrho` for the number of curves; ε `\varepsilon` (PDF 188–189, 206–207).
- ⟨A⟩ for the linear system: `\langle A \rangle`.
- Transposed system: overbar, `\bar{g}`, `\overline{q h}`.
- Old ≠ (an = with a vertical stroke, looks like +): `\neq`.
- ≦, ≧: `\leqq`, `\geqq` (conventions).

## 6. Bibliography

No bibliography; two citation footnotes, journal titles in `pubtitle`.

## 7. Figures and tables

None.

## 8. Render risks

`\mathsf{B}`, `\mathfrak` lower-case letters, `\varrho`: standard in MathJax and LaTeX.

## 9. Unreadable

Nothing unreadable. One broken place supplied: (12), PDF 174 ("= λ" after g).

## 10. Looks wrong in the original (kept as printed)

See notes.md.

## 11. Judgments

See notes.md.
