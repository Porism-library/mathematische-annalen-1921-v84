# Manifest: siegel-1921

Carl Siegel, *Über Näherungswerte algebraischer Zahlen*, Mathematische Annalen 84 (1921),
printed pages 80–99, PDF pages 86–105. The entry begins at the head of PDF 86 and ends with the
date line on PDF 105; the next entry (tschakaloff-1921) begins on PDF 106.

## 1. Front matter

- Title: "Über Näherungswerte algebraischer Zahlen." (PDF 86).
- Byline: "Von Carl Siegel in Göttingen." → `<author>Carl Siegel</author>`, byline kept in a comment.
- No abstract, keywords or subject codes. Closing lines: "Berlin, 31. Dezember 1920." and
  "(Eingegangen am 2. 1. 1921)" (PDF 105).

## 2. Divisions

| printed | PreTeXt | xml:id | PDF |
|---|---|---|---|
| (untitled opening) | `introduction` | – | 86–87 |
| § 1. | section 1, empty title | siegel-1921-section-1 | 87–98 |
| § 2. | section 2, empty title | siegel-1921-section-2 | 98–103 |
| § 3. | section 3, empty title | siegel-1921-section-3 | 103–105 |

## 3. Numbered items

Blocks (statements set upright, run-in spaced heads):

| printed | class | xml:id | PDF |
|---|---|---|---|
| Satz. (unnumbered) | theorem | siegel-1921-theorem-intro | 86 |
| Hilfssatz 1–6 | lemma | siegel-1921-lemma-1 … -6 | 87, 90, 91, 92, 96, 97 |
| Satz 1, Satz 2 | theorem | siegel-1921-theorem-1, -2 | 98 |
| Beweis zu Satz 1 und 2 | proof (titled "zu Satz 1 und 2") | – | 99 |
| Zusatz | corollary, title "Zusatz" | siegel-1921-corollary-zusatz | 102 |
| Hilfssatz 7 | lemma | siegel-1921-lemma-7 | 103 |
| Satz 3, 4, 5 | theorem | siegel-1921-theorem-3, -4, -5 | 103, 104, 105 |
| Beweis. | proof (after Hilfssatz 1–7, Satz 5) | – | |

Equations: (1)–(58), one run through the article; (18) and (32) stand in footnotes 5 and 13.
(19) is printed twice (PDF 92 and again PDF 101).

| labels | treatment | xml:id |
|---|---|---|
| (1)–(17) | `number="yes"` ((11) on its first `mrow`) | siegel-1921-eq-1 … -17 |
| (18) | inline in footnote 5, label written as text | refs → siegel-1921-fn-5 |
| (19)–(31), (33)–(58) | `\tag{N}` (the run is broken by (18)) | siegel-1921-eq-N |
| (19) again, PDF 101 | `\tag{19}` | siegel-1921-eq-19-again |
| (32) | inline in footnote 13 | refs → siegel-1921-fn-13 |

Footnotes 1–15: siegel-1921-fn-1 … -15. Marks 9, 10, 11, 12 are printed inside displays;
each footnote follows its display.

## 4. Numbering

Journal volume, `porism.numbering="article"`. Equations as above. Lemmas and theorems
are numbered by PreTeXt; printed labels kept in `Original` comments and in the link text
of every reference.

## 5. Macros and notation

- `\siegelhouse{#1}` = `\left\lceil #1 \right\rceil`: the box ⌈P⌉ ("das Maximum der absoluten
  Beträge dieser Koeffizienten und ihrer Konjugierten", PDF 87). Added to `main.ptx`.
- ≦/≧ → `\leqq`/`\geqq` (conventions). Old ≠ (= with a vertical stroke) → `\neq`.
- ϑ (curly, the quantity of (1)) → `\vartheta`; θ (closed, the margin in the proof of Satz 1/2) →
  `\theta`. Both appear on PDF 99–100 and are distinct.
- ϱ → `\varrho`; ϰ (index κ) → `\varkappa`; φ → `\varphi`; ε (Grundeinheit) → `\varepsilon`.
- ν is Greek nu throughout (conventions).
- lim with overbar → `\varlimsup`; with underbar (Zusatz) → `\varliminf`; plain lim (footnote 14).
- Field P upright sans-serif → `\mathsf{P}`. Upright Z (PDF 95–96) → `Z`.
- Operator Π (Hilfssatz 3) → `\Pi`; restricted product Π' → `{\prod_\alpha}'`.

## 6. Bibliography

No reference list; two citations in footnotes: footnote 1 (the author's dissertation;
Math. Zeitschrift 10), footnote 8 (Ostrowski, Math. Zeitschr. 4). Titles in `pubtitle`.

## 7. Figures and tables

None.

## 8. Render risks

`\varlimsup`, `\varliminf`, `\doteq`, `\mathsf{P}`, `\varkappa`: standard amsmath/amssymb.

## 9. Unreadable

Nothing unreadable. Low-resolution digit questions listed in the notes.

## 10. Looks wrong in the original

See notes.md.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1921).
