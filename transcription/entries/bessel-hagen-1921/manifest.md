# Manifest: bessel-hagen-1921

Erich Bessel-Hagen, "Über die Erhaltungssätze der Elektrodynamik", Math. Ann. 84,
printed pages 258–276, PDF 264–282 (printed = PDF − 6). The article starts at the top of
PDF 264 and ends with the received date on PDF 282. The neighbouring articles begin on
their own pages, so no page is shared.

## 1. Front matter

- Title as printed: "Über die Erhaltungssätze der Elektrodynamik." (final period dropped).
- Byline: "Von Erich Bessel-Hagen in Göttingen." → `<author>Erich Bessel-Hagen</author>`,
  with the byline in a comment.
- No abstract, no date beyond "(Eingegangen am 3. 3. 1921.)" at the end (kept as a closing `p`).
- Acknowledgement: the last paragraph of § 7 (Emmy Noether, Paul Hertz), kept as text.

## 2. Divisions

| printed | title | id |
|---|---|---|
| (none) | introduction, PDF 264–266 | `introduction` |
| § 1 | Die E. Noetherschen Sätze | `bessel-hagen-1921-section-noethersche-saetze` |
| § 2 | Anwendung auf das n-Körperproblem | `bessel-hagen-1921-section-n-koerperproblem` |
| § 3 | Übersicht über die im folgenden gebrauchten Bezeichnungen | `bessel-hagen-1921-section-bezeichnungen` |
| § 4 | Die Invarianz der Maxwellschen Gleichungen gegen die konforme Gruppe | `bessel-hagen-1921-section-konforme-gruppe` |
| § 5 | Aufstellung der formalen Identitäten | `bessel-hagen-1921-section-formale-identitaeten` |
| § 6 | Einführung der physikalischen Ansätze | `bessel-hagen-1921-section-physikalische-ansaetze` |
| § 7 | Die physikalische Deutung der Ergebnisse | `bessel-hagen-1921-section-physikalische-deutung` |

PreTeXt numbers the sections 1–7, which matches the printed §§.

## 3. Numbered items

Equations (1)–(28) run through the article, at the left margin. Each one is `number="yes"`,
in order, so the build shows the printed numbers. Multi-line systems with one number
((8), (9), (10), (11), (12), (13), (17), (23), (24), (25), (27)) are `md` with `mrow`s, and the number
is on the first row. Rows lettered a), b), … (or a_r), a_z), … in (25), (27)) carry the letter
as text in the row.

Hand-labelled: `(27 b_z)` (PDF 281, `bessel-hagen-1921-eq-27bz`, `\tag{27 b$_z$}`) and the
second `(27)` for c), d_r), d_z) (PDF 282, `bessel-hagen-1921-eq-27cd`, `\tag{27}`).

| label | PDF | id |
|---|---|---|
| (1)–(3) | 266 | eq-1 … eq-3 |
| (4)–(5) | 267 | eq-4, eq-5 |
| (6)–(8) | 268 | eq-6 … eq-8 |
| (9)–(10) | 269 | eq-9, eq-10 |
| (11) | 270 | eq-11 |
| (12)–(13) | 271 | eq-12, eq-13 |
| (14)–(15) | 274 | eq-14, eq-15 |
| (16)–(18) | 276 | eq-16 … eq-18 |
| (19)–(20) | 277 | eq-19, eq-20 |
| (21)–(23) | 278 | eq-21 … eq-23 |
| (24) | 279 | eq-24 |
| (25)–(26) | 280 | eq-25, eq-26 |
| (27), (28), (27 b_z) | 281 | eq-27, eq-28, eq-27bz |
| (27) c, d_r, d_z | 282 | eq-27cd |

(All ids have the prefix `bessel-hagen-1921-`.)

Unnumbered theorem-like statements (italic, no heading):
- PDF 267, the first Noether theorem → `theorem` `bessel-hagen-1921-theorem-noether-1`.
- PDF 282, "Der gemeinsame Schwerpunkt …" → `theorem` `bessel-hagen-1921-theorem-schwerpunkt`.
- PDF 282, "Die Summe der elektromagnetischen Hauptträgheitsmomente …" → `theorem`
  `bessel-hagen-1921-theorem-traegheitsmomente`.
- PDF 269, the second Noether theorem is an italic daß-clause inside a sentence → `em` (judgment).

Table: "Tabelle der Bezeichnungen", PDF 272–274 → `table` `bessel-hagen-1921-table-bezeichnungen`.

Footnotes 1)–23), numbered through the article → `bessel-hagen-1921-fn-1` … `-fn-23`.

## 4. Numbering scheme

The journal-volume numbering (`porism.numbering="article"`): equations numbered 1, 2, … within
the chapter, with no prefix. Nothing to add to the publication file.

## 5. Macros and notation

No new macros. Notation (v. Laue's):
- Fraktur vectors and tensors: 𝔯 `\mathfrak{r}`, 𝔤 `\mathfrak{g}`, 𝔭 `\mathfrak{p}`, 𝔖, 𝔈, ℌ, 𝔮, 𝔉,
  𝔊 (total momentum, and the groups 𝔊_ϱ, 𝔊_∞ϱ, 𝔊_15), 𝔏, ℭ.
- Fraktur operators: `\mathop{\mathfrak{div}}` (tensor divergence), `\mathop{\mathfrak{Rot}}` (15);
  roman `\operatorname{div}`, `\operatorname{Div}`; four-dimensional `\mathop{\Delta iv}` (14).
- `[[\cdot,\cdot]]` and `[\mathfrak{r} \times \mathfrak{p}]` as printed.
- Greek: `\varphi`, `\varrho`, `\varepsilon`, `\kappa` (gravitational constant), `\Lambda`, `\psi`.
- `\leqq` (conventions). "≠" is printed as the old =|= sign (looks like +) → `\neq`.
- Variational integrals with bars above and below the integral sign:
  `\overline{\underline{\int}}`, `\overline{\underline{\iiiint}}`.

## 6. Bibliography

No reference list. Citations are footnotes. Every journal or book title is in `pubtitle`:
Göttinger Nachrichten, Ges. math. Abhandl., Proc. London Math. Soc., Geometrie der
Berührungstransformationen, Aether and matter, Seminarvorträge …, Die Relativitätstheorie,
Ann. d. Phys., Gött. Nachr., Vorlesungen über Dynamik, Die Entwicklung der Mathematik im
neunzehnten Jahrhundert, Encycl. d. math. Wissenschaften, Theorie der Transformationsgruppen.

## 7. Figures and tables

No figures. One two-column table across three pages (column heads repeated on each page), with
long cells. A PreTeXt cell holds no display, so the formulas are `line`s holding `m`.

## 8. Render risks

- `\sideset{}{'}\sum` (PDF 271, the primed sum): it needs amsmath and MathJax's AMS extension.
- `\begin{array}{c|c} … \hline …` in table cells (block matrices, PDF 273–274).
- `\overline{\underline{\iiiint}}`.
- `\mathfrak{div}`, `\mathfrak{Rot}`: Fraktur words.
- Long rows in (25) d_r (it runs into the margin in the original too) and the very long inline
  formula in footnote 20.

## 9. Unreadable

- PDF 278, (23 a): the `\partial x` of the first denominator is not printed (broken type); supplied
  from b)–d) with an `UNREADABLE` comment.

## 10. Looks wrong in the original (kept as printed)

- PDF 264: `c^4 t^2` in x² + y² + z² − c⁴t² = 0 (c² meant; c² dt² on PDF 265).
- PDF 266: "Erweitungen" (for "Erweiterungen").
- PDF 269, (10): `(-1)^r` where the derivative order is σ.
- PDF 282, (27 d_z): integrand `𝔯 W_e/c²` without the square (𝔯² expected, cf. (25 d_z)).

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (historical article).
