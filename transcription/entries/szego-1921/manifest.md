# Manifest: szego-1921

G. Szegö, Über die Randwerte einer analytischen Funktion. Math. Ann. 84, printed pages
232–244 (PDF 238–250). The article starts at the top of PDF 238 (title) and ends with
"(Eingegangen am 1. 2. 1921.)" on PDF 250; neither page is shared with a neighbour.

## 1. Front matter

- Title (PDF 238): "Über die Randwerte einer analytischen Funktion*)." The footnote *) on the
  title is hung on the first words of the text ("Im Laufe").
- Byline: "Von G. Szegö in Berlin." → `<author>G. Szegö</author>`.
- Closing line (PDF 250): "(Eingegangen am 1. 2. 1921.)".
- No abstract, keywords, subject codes.

## 2. Divisions

| printed | page | PreTeXt | xml:id |
|---|---|---|---|
| (introduction, untitled) | 238–239 | `introduction` | — |
| § 1. Über die positive Darstellung einer Klasse reeller Funktionen. | 240 | section 1 | szego-1921-section-1 |
| § 1, 1. Die Bedingung ist notwendig. | 241 | subsection 1.1 | szego-1921-section-1-part-1 |
| § 1, 2. Die Bedingung ist hinreichend. | 243 | subsection 1.2 | szego-1921-section-1-part-2 |
| § 2. Ein Satz über die Randwerte einer analytischen Funktion. | 244 | section 2 | szego-1921-section-2 |
| § 3. Bemerkungen. | 245 | section 3 | szego-1921-section-3 |
| § 3, 1. | 245 | subsection 3.1 (empty title) | szego-1921-section-3-part-1 |
| § 3, 2. | 246 | subsection 3.2 (empty title) | szego-1921-section-3-part-2 |
| § 3, 3. | 249 | subsection 3.3 (empty title) | szego-1921-section-3-part-3 |

The numbered paragraphs "1.", "2.", "3." inside § 1 and § 3 are cited ("Abschnitt 1 von § 1",
"Abschnitt 2 von § 1"), so they are subsections; PreTeXt numbers them 1.1, 1.2, 3.1–3.3.

## 3. Numbered and unnumbered items

Equations (one run for the article):

| printed | page | xml:id | markup |
|---|---|---|---|
| (1) | 240 | szego-1921-eq-1 | number="yes" (in the definition) |
| (2) | 241 | szego-1921-eq-2 | number="yes" (first mrow) |
| (3) | 243 | szego-1921-eq-3 | number="yes" |
| (4) | 247 | szego-1921-eq-4 | number="yes" (in theorem) |
| (4') | 249 | szego-1921-eq-4prime | `\tag{4'}` |

Unnumbered statements set in italics without a heading, marked as blocks:

| what | page | class | xml:id |
|---|---|---|---|
| Fatou's theorem | 238–239 | theorem | szego-1921-theorem-fatou |
| Theorem of F. and M. Riesz | 239 | theorem | szego-1921-theorem-riesz |
| The main Theorem | 239 | theorem | szego-1921-theorem-main |
| Fejér's theorem | 240 | theorem | szego-1921-theorem-fejer |
| "positiv dargestellt" | 240 | definition | szego-1921-definition-positiv |
| Klasse (K) | 241 | definition | szego-1921-definition-klasse-k |
| Theorem of § 1 | 241 | theorem | szego-1921-theorem-darstellbar |
| Toeplitz-form minimum (Satz) | 242 | theorem | szego-1921-theorem-minimum |
| Two Sätze of § 2 | 245 | theorem ×2 | szego-1921-theorem-randwerte-1, -2 |
| Extremal property of D(z), with (4) | 247 | theorem | szego-1921-theorem-extremal |
| General form of the Hilfssatz | 247–248 | theorem | szego-1921-theorem-minimum-alpha |
| Special case φ = 1 (Schur) | 249 | theorem | szego-1921-theorem-schur |

The italic question on PDF 241 and the italic phrases in § 3 (PDF 246) are `em` in paragraphs.

Footnotes: *) on the title and 1)–20), each `szego-1921-fn-N` (`-fn-title` for *)).

## 4. Numbering

Journal volume: `porism.numbering="article"`; equations (1)–(4) numbered by PreTeXt, (4')
hand-tagged.

## 5. Macros and notation

No new macros. θ is the closed theta (`\theta`), φ the open phi (`\varphi`), ν Greek
(`\nu`), ≦/≧ (`\leqq`/`\geqq`), ≡ (`\equiv`), ℜ (`\Re`), ~ (`\sim`), conjugates `\bar{}`,
old not-equal sign (PDF 241) `\neq`.

## 6. Bibliography

Footnote citations only, no reference list; journal titles in `pubtitle`.

## 7. Figures and tables

None.

## 8. Render risks

None beyond ordinary LaTeX.

## 9. Unreadable

Nothing unreadable. Broken glyphs supplied from context: see notes (PDF 240 "2π", PDF 248 μ).

## 10. Looks wrong in the original

- PDF 245: the Parseval formula lacks the factor e^{iνθ} under the integral.
- PDF 240, 245: "|a_n|^2 ..." without the "+" before the final dots.
- PDF 248: "gehör" for "gehört" at the line end.

## 11. Judgments

See notes.md.
