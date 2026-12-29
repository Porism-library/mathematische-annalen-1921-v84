# Manifest: perron-1921-2

Oskar Perron, *Lineare Differentialgleichungen unendlich hoher Ordnung mit ganzen rationalen
Koeffizienten*, Math. Ann. 84, printed pages 31–42, PDF pages 37–48. The entry takes all of
PDF 37 to 48: it begins at the head of PDF 37 and ends with "(Eingegangen am 22. 3. 1921.)" on PDF 48,
whose lower half is blank.

## 1. Front matter

- Title (PDF 37), printed with a closing full stop (left out of the `title`).
- Byline: "Von Oskar Perron in Heidelberg." → `<author>Oskar Perron</author>`, with a comment.
- Date at the end: "(Eingegangen am 22. 3. 1921.)", a closing paragraph.
- No abstract, no keywords.

## 2. Divisions

| printed | title | PDF | id |
|---|---|---|---|
| § 1. | Die Aufgabe und Zusammenstellung der Resultate | 37 | perron-1921-2-section-aufgabe |
| § 2. | Ein Hilfssatz über Summengleichungen | 40 | perron-1921-2-section-hilfssatz |
| § 3. | Beweis der beiden Sätze | 41 | perron-1921-2-section-beweis |
| § 4. | Der Rang der Matrix (19) | 44 | perron-1921-2-section-rang |
| § 5. | Nachträgliche Befreiung von einer einschränkenden Voraussetzung | 47 | perron-1921-2-section-befreiung |

PreTeXt numbers the sections 1–5, as printed.

## 3. Numbered items

| printed | class | PDF | id |
|---|---|---|---|
| A.–F. (statements on the Stufe) | `ol` with `marker="A."` in a `p` | 37–38 | perron-1921-2-satz-a … -f |
| Satz 1 | theorem (PreTeXt 1) | 38–39 | perron-1921-2-theorem-1 |
| Satz 2 | theorem (PreTeXt 2) | 39 | perron-1921-2-theorem-2 |
| Hilfssatz | lemma, unnumbered in print (PreTeXt 3) | 40 | perron-1921-2-hilfssatz |
| (I)–(V), (VI) | hand-tagged displays in the Hilfssatz | 40 | perron-1921-2-equation-I … VI |
| (1)–(32) | numbered displays, `number="yes"` | 38–47 | perron-1921-2-equation-N |
| (21a) | hand-tagged `\tag{21a}` | 44 | perron-1921-2-equation-21a |
| footnotes 1–14 | `fn` | 37–46 | perron-1921-2-fn-N |

Unnumbered displays: PDF 37: 1; 39: 2; 40: 3 (besides the labelled); 41: 2; 42: 3; 44: 2; 45: 1;
46: 2; 47: 3.

## 4. Numbering

Journal volume, `porism.numbering="article"`: equations (1)–(32) run in order; (21a), (I)–(VI)
by hand. Blocks: Satz 1, Satz 2 are PreTeXt's 1, 2; the Hilfssatz becomes 3.

## 5. Macros and notation

No new macros. ≦/≧ → `\leqq`, `\geqq` (conventions). Old ≠ ("+" with stroke) → `\neq`.
ϑ → `\vartheta` (conventions, Perron). φ → `\varphi`. ϱ (curly rho) → `\varrho`. ψ in § 5.
ν as index → `\nu` (conventions). κ (C_κ, x_{νκ}) → `\kappa`. Matrices (19), (27) in double bars → `Vmatrix`.

## 6. Bibliography

No reference list; citations in footnotes: Hilb, Math. Annalen 82 (1920) (outside book);
Hilb 2. Mitteilung (`hilb-1921`); Hilb 3. Mitteilung (`hilb-1921-2`); H. von Koch, Arkiv för
Matematik, Astronomi och Fysik 16 (1921); Perron, this volume p. 1 (`perron-1921`); Perron,
Math. Annalen 70 (1911); Hilb, Math. Annalen 82 (1921).

## 7. Figures and tables

None.

## 8. Render risks

`\tag*{(II), (III)}` on a braced pair; `Vmatrix`; `pmatrix` with commas in entries.

## 9. Unreadable

Nothing unreadable.

## 10. What looks wrong in the original

See notes.md.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1921 article).
