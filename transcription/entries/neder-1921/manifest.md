# Manifest: neder-1921, Zur Theorie der trigonometrischen Reihen

Printed pages 117–136, PDF 123–142. The entry starts at the top of PDF 123, which it does not share with another entry, and runs to the end of PDF 142, including the place and date, the received date, and the "Zusatz" after them. Schauffler's article starts on PDF 143.

## 1. Front matter

- Title: "Zur Theorie der trigonometrischen Reihen." (PDF 123)
- Byline: "Von Ludwig Neder in Göttingen." → `<author>Ludwig Neder</author>`
- No abstract. There is an unheaded opening paragraph ("Die drei Abschnitte ...", with footnote 1); it is the chapter's `introduction`.
- At the end (PDF 142): "Göttingen, 17. Oktober 1920.", "(Eingegangen 31. 12. 1920.)", and a "Zusatz zu Abschn. III, § 1, Abs. 2".

## 2. Divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Abschnitt I. Eine Ergänzung zu Riemanns Theorie der trigonometrischen Reihen | section 1 | neder-1921-section-riemann |
| Abschnitt II. Eine von Herrn M. Riesz gestellte Frage | section 2 | neder-1921-section-riesz-frage |
| § 1. | subsection 2.1 | neder-1921-subsection-fragestellung |
| § 2. | subsection 2.2 | neder-1921-subsection-teilintervall |
| § 3. | subsection 2.3 | neder-1921-subsection-cantor-menge |
| § 4. | subsection 2.4 | neder-1921-subsection-beispiel |
| Abschnitt III. Konvergenz trigonometrischer Reihen und Größenordnung der Koeffizienten | section 3 | neder-1921-section-groessenordnung |
| § 1. | subsection 3.1 | neder-1921-subsection-plancherel |
| § 2. | subsection 3.2 | neder-1921-subsection-bezeichnungen |
| § 3. | subsection 3.3 | neder-1921-subsection-reduktion |
| § 4. | subsection 3.4 | neder-1921-subsection-divergente-potenzreihe |
| § 5. | subsection 3.5 | neder-1921-subsection-koeffizienten-wahl |

The §§ have no titles (`<title/>`). Abschnitt I has no §§.

## 3. Numbered and unnumbered items

| printed | page (PDF) | class | xml:id |
|---|---|---|---|
| Hilfssatz 1 | 124 | lemma | neder-1921-lemma-1 |
| Hilfssatz 2 | 124 | lemma | neder-1921-lemma-2 |
| Hauptsatz (unnumbered) | 125 | theorem, title | neder-1921-theorem-hauptsatz |
| Hilfssatz 3 | 127 | lemma | neder-1921-lemma-3 |
| Riemanns Lokalisationssatz (unnumbered) | 127 | theorem, title | neder-1921-theorem-lokalisationssatz |
| Hilfssatz 4 | 128 | lemma | neder-1921-lemma-4 |
| Satz von Hobson (unnumbered) | 128 | theorem, title | neder-1921-theorem-hobson |
| Ein Satz über die gleichmäßige Konvergenz der Potenzreihen auf dem Rande des Konvergenzkreises (unnumbered) | 129 | theorem, title | neder-1921-theorem-potenzreihen-rand |
| Satz I | 132 | theorem, title "I" | neder-1921-theorem-satz-I |
| Satz II | 133 | theorem, title "II" | neder-1921-theorem-satz-II |
| Plancherel's theorem, italic, no heading ("den Satz:") | 137 | theorem | neder-1921-theorem-plancherel |
| § 4 statement, italic, no heading | 139 | theorem | neder-1921-theorem-divergente-potenzreihe |
| § 5 statement, italic, no heading ("Nachweis, daß ...") | 141 | theorem | neder-1921-theorem-koeffizienten-wahl |

Each "Beweis." is a `proof`; "Beweis. Klar." too.

Equations. The numbering starts again in each Abschnitt, so all labels are hand tags (`\tag{n}`):
- I: (1) neder-1921-equation-I-1 … (7) neder-1921-equation-I-7 (PDF 124–129)
- II: (37), (38), Riesz's own numbers, quoted (neder-1921-equation-II-37, -II-38, PDF 131); (1)–(10) neder-1921-equation-II-1 … -II-10 (PDF 131–135)
- III: (1)–(6) neder-1921-equation-III-1 … -III-6 (PDF 137–142); (1) and (4) are braced statements in words.

Footnotes 1–35, numbered through the article. Those cited inside the article have ids: neder-1921-fn-9, -12, -23, -32, -35.
Paragraph targets: neder-1921-p-alpha-zwei (III § 1, Abs. 2), neder-1921-p-zusatz (the Zusatz).

## 4. Numbering

The book's publication file applies. Theorem-like blocks share one counter, so the build shows Lemma 1, Lemma 2, Theorem 3 (Hauptsatz), Lemma 4 (Hilfssatz 3), and so on. The printed labels are kept in titles and comments. All equations are hand-tagged.

## 5. Macros and notation

- New macro: `\nedercossin` = `\genfrac{}{}{0pt}{}{\cos}{\sin}`, the stacked "cos over sin" (PDF 124, 127).
- ε: open lunate epsilon → `\varepsilon`. ρ: curly → `\varrho`. φ: `\varphi` (book convention).
- Fraktur: 𝔗 `\mathfrak{T}`, 𝔓 `\mathfrak{P}`, 𝔐 `\mathfrak{M}`. ℜ, ℑ (Fraktur R, J for real and imaginary parts) are written `\Re`, `\Im`.
- `\leqq`, `\geqq` (book convention); ≢ → `\not\equiv`.
- Primed sum Σ′ → `\sideset{}{'}\sum`.
- The bar over 𝔗 → `\overline{\mathfrak{T}}`; the bar over s and ε → `\bar{}`.
- ν, the index beside n and μ, is Greek throughout (pointed bottom, compared on PDF 134–135).

## 6. Bibliography

There is no list of references. All citations are in footnotes, and journal and book titles are in `pubtitle`.

## 7. Figures and tables

None.

## 8. Render risks

`\sideset` (MathJax AMS; amsmath in LaTeX), `\genfrac`, `\mathfrak`, `\Re`/`\Im`.

## 9. Unreadable

None. Worn spots are listed in the notes.

## 10. What looks wrong in the original

See notes.md: PDF 132 (2) m_ν; PDF 133 𝔗(x) for 𝔗_0(x); PDF 134 fn 25 β(α).

## 11. Judgments

See notes.md.
