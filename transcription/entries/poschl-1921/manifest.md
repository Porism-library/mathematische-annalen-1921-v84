# Manifest: poschl-1921

Theodor Pöschl, *Ebene Bipotentiale, die nur von einer Veränderlichen abhängen*,
Math. Ann. 84, printed pages 143–148 (PDF 149–154). The article starts at the top of PDF 149
(after a blank upper half) and ends on PDF 154, which it fills. No neighbour shares a page.

## 1. Front matter

- Title (PDF 149), bold: "Ebene Bipotentiale. die nur von einer Veränderlichen abhängen."
  The mark after "Bipotentiale" prints as a period; read as a comma whose tail is worn
  (the survey and sense have a comma). Final period not kept (PreTeXt).
- Byline: "Von Theodor Pöschl in Prag." → `<author>Theodor Pöschl</author>`.
- Date line at the end (PDF 154): "(Eingegangen am 21. 3. 1921.)".
- After it, a small-type addendum "Zusatz bei der Korrektur." (spaced type, run-in), PDF 154.

## 2. Divisions

| printed | page | id |
|---|---|---|
| 1. Kennzeichnung des Problems. | 143 (PDF 149) | poschl-1921-section-1 |
| 2. Ansatz und Integration. | 144 (PDF 150) | poschl-1921-section-2 |
| 3. Die Lösungen. | 146 (PDF 152) | poschl-1921-section-3 |
| 4. Sonderfälle. | 148 (PDF 154) | poschl-1921-section-4 |

PreTeXt's section numbers 1–4 match the printed ones.

Inside § 3, three cases I., II., III. (run-in Roman numerals) → `paragraphs` titled I, II, III
(ids poschl-1921-case-I/II/III); "Fall I", "Fall II" in § 4 are xrefs to them.
Inside § 4, cases a), b), c) → run-in words of the paragraphs (not cited).

## 3. Numbered items

Equations (1)–(32), consecutive, one display each, `number="yes"`, ids poschl-1921-eq-N:
(1)–(8) PDF 150; (9)–(15) PDF 151; (16)–(21) PDF 152; (22)–(29) PDF 153; (30)–(32) PDF 154.
(32′) PDF 154: hand tag `\tag{32'}`, id poschl-1921-eq-32prime.
(9) and (11) are two-line systems with a left brace, one number each.

Unnumbered displays: PDF 150: 1 (after (4)); PDF 151: 4 (the "oder" line after (13), and
three after (15)); PDF 152: 5 (after (17); two-line chain after it; three after (20));
PDF 153: 0; PDF 154: 2 (A₁ = A₁* + iB₁*, and A, B; the line f(ζ), X, U in § 4 c).
Plus the article's inline maths.

Display count per page (numbered + unnumbered): 150: 8+1; 151: 7+4; 152: 6+5 (two-line chain
counted as one); 153: 8+0; 154: 4+3 (A₁-line and "und"-line as two displays).

Footnotes: 1) PDF 149 (Math. Zeitschrift 11 (1921)), 2) PDF 149 (Levi-Civita, Memorie di
Torino). ids poschl-1921-fn-1, -fn-2.

## 4. Numbering

Journal volume, `porism.numbering="article"`: equations numbered 1, 2, ... within the article.

## 5. Macros and notation

- Δ (italic capital delta) for the Laplacian: `\Delta`; Δ* : `\Delta^*`.
- Fraktur hyperbolic functions 𝔖in, 𝔈of: new macros `\poschlSin`, `\poschlCof`
  (`\mathop{\mathfrak{S}\mathrm{in}}`, `\mathop{\mathfrak{C}\mathrm{of}}`).
- ℜ (Fraktur R, real part): `\mathfrak{R}`.
- ≡ in (2): `\equiv`.
- φ curly: `\varphi` (book convention). ω, ξ, η, ζ, λ.
- Bars: `\overline{P}`, `\bar{w}`, `\bar{\zeta}`, `\bar{A}`.

## 6. Bibliography

No bibliography; two footnote citations and one in the Zusatz:
Math. Zeitschrift 11 (1921); Memorie di Torino (2) 49 (1899); Jahresb. d. D. Math.-Ver. 25 (1916).

## 7. Figures and tables

None.

## 8. Render risks

Fraktur letters in `\mathop`: standard amssymb, safe.

## 9. Unreadable

Nothing unreadable. Tiny exponents in (30), (31) on PDF 154 (ξ vs ζ) not legible by shape;
see judgments.

## 10. Looks wrong in the original

- PDF 154, § 4 b): settled on 2026-12-29: the sign prints as ≠ in its old upright form (two
  bars and a stroke), so the entry has p = q ≠ 0 and nothing is wrong here.

## 11. Judgments

- Title punctuation (PDF 149): comma (printed mark looks like a period).
- Fraction bars that do not print (worn): (6), the display after (15) φ″/φ′ = 2φ − a,
  the operators 2∂/∂ζ in the line after (12), (26)/(27) fractions 1/p: written as fractions.
- Second operator in "2∂/∂ζ und 2∂/∂ζ̄" (PDF 151, twice) read as ζ̄; the bar merges with the
  fraction rule.
- Exponents in (30) read pζ, p̄ζ (form (22), "ω wieder von der Form (22)"); in (31) 2pξ, 2p̄ξ
  (form (24)).
- (18) minus sign printed with a wavy stroke: read as minus.
- Closing modulus bar in (2) faint: read |f′(ζ)|².
