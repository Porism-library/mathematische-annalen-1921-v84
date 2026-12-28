# Manifest: kneser-1921, "Untersuchungen zur Quantentheorie"

Hellmuth Kneser, Mathematische Annalen 84, printed pages 277–302, PDF pages 283–308.
The entry starts at the head of PDF 283 and ends with "(Eingegangen am 22. 7. 1921.)"
on PDF 308; the next entry (schmeidler-1921) begins on PDF 309.

## 1. Front matter

- Title (PDF 283): "Untersuchungen zur Quantentheorie."
- Byline: "Von Hellmuth Kneser in Göttingen." → `<author>Hellmuth Kneser</author>`.
- No abstract, keywords, date line other than "(Eingegangen am 22. 7. 1921.)" at the end (PDF 308).

## 2. Divisions

| printed | PDF | element | xml:id |
|---|---|---|---|
| Einleitung. | 283–284 | `introduction` (no title; heading in a comment, as in jung-1921) | — |
| I. Besondere Quantenvorschriften. | 284 | `section` (PreTeXt 1) | kneser-1921-teil-1 |
| § 1. Vorbereitungen. | 284 | `subsection` | kneser-1921-art-1 |
| § 2. Kanonische Variable. | 285 | `subsection` | kneser-1921-art-2 |
| § 3. Hamiltonsche Differentialgleichung. Trennung der Variablen. | 286 | `subsection` | kneser-1921-art-3 |
| § 4. Die Quantenvorschrift nach Sommerfeld und Epstein. | 289 | `subsection` | kneser-1921-art-4 |
| § 5. Die Quantenvorschrift nach Schwarzschild. Eindeutigkeit der Quantenvorschrift. | 294 | `subsection` | kneser-1921-art-5 |
| § 6. Weitere Formulierungen der Quantenvorschrift. | 296 | `subsection` | kneser-1921-art-6 |
| II. Allgemeine Quantenvorschrift. Eindeutige Integrale. | 299 | `section` (PreTeXt 2) | kneser-1921-teil-2 |
| § 7. Die allgemeine Quantenvorschrift von Planck. | 299 | `subsection` | kneser-1921-art-7 |
| § 8. Existenz zweier eindeutigen Integrale bei n = 2. | 300 | `subsection` | kneser-1921-art-8 |
| § 9. Anschluß an ein bedingt periodisches System. | 303 | `subsection` | kneser-1921-art-9 |
| Anhang. Topologische Hilfssätze. | 306–308 | `section` (PreTeXt 3) | kneser-1921-anhang |

The §§ are numbered through the article (§ 7 opens Teil II); the ids `kneser-1921-art-N`
let the house style show "§ N".

## 3. Numbered and labelled items

Equations (labels at the left margin, numbered through the article):

| label | PDF | id | markup |
|---|---|---|---|
| (1) | 285 | kneser-1921-eq-1 | `number="yes"` |
| (1') | 285 | kneser-1921-eq-1p | `\tag{1'}` |
| (2a) | 285 | kneser-1921-eq-2a | `\tag` |
| (2a') | 285 | kneser-1921-eq-2ap | `\tag` |
| (2b) | 285 | kneser-1921-eq-2b | `\tag` |
| (2b') | 285 | kneser-1921-eq-2bp | `\tag` |
| (2c) | 285 | kneser-1921-eq-2c | `\tag` |
| (3) | 286 | kneser-1921-eq-3 | `\tag` (the run skips (2)) |
| (3') | 286 | kneser-1921-eq-3p | `\tag` |
| (4) | 287 | kneser-1921-eq-4 | `\tag` |
| (5) | 287 | kneser-1921-eq-5 | `\tag` |
| (6) | 287 | kneser-1921-eq-6 | `\tag`, on the second line |
| (7) | 288 | kneser-1921-eq-7 | `\tag` |
| (7') | 288 | kneser-1921-eq-7p | `\tag` |
| (8) | 291 | kneser-1921-eq-8 | `\tag` |
| (9) | 293 | kneser-1921-eq-9 | `\tag` |
| (10) | 304 | kneser-1921-eq-10 | `\tag`, on the line Φ = Φ₀ + μΦ₁ + … |

Prescriptions labelled with Fraktur capitals in the left margin (italic statements set in):

| label | PDF | id | markup |
|---|---|---|---|
| (𝔄) Sommerfeld–Epstein | 289–290 | kneser-1921-vorschrift-A | `p` with label `<m>(\mathfrak{A})</m>`, statement in `em` |
| (𝔅) Schwarzschild | 294 | kneser-1921-vorschrift-B | same |
| (ℭ) Einstein–Hilbert | 296–297 | kneser-1921-vorschrift-C | same |
| (𝔇) Π_i = n_i h | 297 | kneser-1921-vorschrift-D | same |
| (𝔈) Planck | 299 | kneser-1921-vorschrift-E | same |

Unlabelled italic statements:

| what | PDF | id | markup |
|---|---|---|---|
| Questions 1, 2, 3 | 283 | kneser-1921-frage-1/2/3 | `p` "1. …" with `em` |
| "die ursprünglichen Koordinaten sind reguläre periodische Funktionen der Q" | 293 | — | `em` in the paragraph |
| Ergodenhypothese | 300 | kneser-1921-ergodenhypothese | `p` with `em` |
| result of § 8 ("Hat ein System von zwei Freiheitsgraden …") | 303 | kneser-1921-satz-n2 | `theorem` (no heading printed) |
| Adiabatenhypothese | 305 | kneser-1921-adiabatenhypothese | `p` with `em` |
| final prescription of § 9 | 306 | kneser-1921-vorschrift-schluss | `p` with `em` |
| first Hilfssatz ("Eine geschlossene Fläche …") | 306 | kneser-1921-hilfssatz-1 | `lemma` (no heading printed) |
| cases 1.–4. of the second Hilfssatz | 307 | kneser-1921-typus-1…4 | `ol`, cited as "Typus 3/4" |

Footnotes 1)–12), numbered through the article: fn 1–3 (PDF 283), 4–6 (284), 7 (292),
8 (295), 9 (296), 10 (300), 11 (303), 12 (305). Repeated marks for earlier footnotes
(4 on 287; 1, 2 on 289; 3 on 294 and 298; 9 on 298; 5 on 299; 10 inside fn 11) are
`xref`s to the footnote with the printed mark as custom text.

No figures, no tables.

## 4. Numbering

The volume's `porism.numbering="article"`: (1) is the only display numbered by PreTeXt;
every other label is a hand `\tag`. Sections I, II and the Anhang take PreTeXt's 1, 2, 3.

## 5. Macros and notation

No new macros. Notation: dots for time derivatives; ring accent `\mathring{q}`,
`\mathring{p}`, `\mathring{P}` for initial values / singularities; Fraktur 𝔖 (system),
𝔑 (mean motions), 𝔊 (Gebilde, Gebiet), 𝔉 (surface), 𝔘 (neighbourhood), 𝔅 (neighbourhoods
in the Anhang), ℭ, 𝔇 (curves, set of curves), and the prescription labels 𝔄–𝔈; italic
capital Greek Φ, Ψ, Π written `\Phi`, `\Psi`, `\Pi`; `\varphi` for φ (book convention);
`\leqq` for ≦; `\oint` for the closed-path integral (PDF 290); the old "+ with a stroke"
not-equal sign as `\neq`.

## 6. Bibliography

None; citations are in footnotes, journal and book titles in `pubtitle`.

## 7. Figures and tables

None.

## 8. Render risks

Fraktur capitals (`\mathfrak`), `\mathring`, `vmatrix`/`pmatrix`, `aligned` inside
`\left. … \right\}` (PDF 295). All standard amsmath/amssymb.

## 9. Unreadable

Nothing left unreadable. Broken glyphs read at their sensible value are listed in notes.md.

## 10. What looks wrong in the original

See notes.md, "Looks wrong in the original".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1921).
