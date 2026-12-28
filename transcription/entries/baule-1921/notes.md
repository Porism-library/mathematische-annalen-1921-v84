# Notes: baule-1921

B. Baule, "Über Kreise und Kugeln im Riemannschen Raum. II", printed pages 202–215 (PDF 208–221).
File: `source/entries/baule-1921.ptx`. Manifest: `manifest.md` beside this file.

## What was done

- Pass 1: read every page image against the OCR text (`./scan pagetext 208 221`) and wrote the manifest.
- Pass 2: took the prose from the OCR and checked it against the page images. Read the mathematics
  from zooms at 300–1200 dpi, with one or more zooms for every display. The OCR of the mathematics
  is useless, so nothing in the formulas comes from it.
- Pass 3: `./scan validate` is clean and every reference has its target. Displays were counted on
  each page and the file has the same number (4, 5, 9, 4, 5, 7, 8, 5, 6, 5, 11, 4 on PDF 209–220).
- No new macros, no figures, no edits to `main.ptx`.

## Structure

- Byline "Von B. Baule in Graz." → `<author>B. Baule</author>`, with the byline kept in a comment.
- The article's own table of contents (under the byline, PDF 208) is a `ul marker=""` in the
  `introduction`. Each "§ n." links to its section.
- § 1–§ 5 are `section`s, numbered 1–5 by PreTeXt, the same as the print. **Renumbered divisions:** none.
- The italic result on PDF 215 ("Wenn sämtliche Kurven … sein.") has no heading in print. It is a
  `theorem` (`baule-1921-theorem-resultat`), as the standing rule says, so PreTeXt adds a heading.
- Closing address line and "(Eingegangen am 3. 4. 1921.)" are plain paragraphs, as in the other entries.

## Equation numbering (reviewer, please check)

- (1)–(27) are `number="yes"` and form an unbroken run.
- **The page prints no label (28) and no label (30).** The text cites "Die Achsen des
  Krümmungsellipsoides (28)" (PDF 218) and "die Gleichung (30) für λ" (PDF 219). The only
  candidates are the unlabelled displays R_ik ξ^i ξ^k = 1 (PDF 218) and |g_ik − λR_ik| = 0
  (PDF 219). I zoomed both rows across the full width and found no label. Both displays stay
  unlabelled, with ids `baule-1921-equation-ellipsoid` and `baule-1921-equation-lambda`. The
  citations "(28)" and "(30)" are `xref text="custom"` to them, each with a comment. This is a
  judgment.
- Because (28) is missing, (29) and (31)–(39) are not the next number in the run, so they are
  hand-labelled with `\tag{N}` (the standing rule), and references to them use `text="custom"`.
- (16): the scan cuts the left margin and shows only the ")" of the label. The run fixes it as (16).

## Glyph choices

- ρ is printed in the curly form ϱ, so it is written `\varrho` throughout, like the book's φ → `\varphi`.
  (Perron's entry uses `\rho` and Alexandrow's `\varrho`, so the book needs one rule.)
- ϑ in the four vectors ξ, η, ζ, ϑ (PDF 217) has the open curly form, so `\vartheta`.
- 1/τ: the glyph is a small τ, not r (PDF 208, 209, 212).
- α (open, fish-shaped) and Latin a are told apart throughout. α_{ik,rs}, α_ii and α(φ) are Greek.
  a(φ), a′, a″ and the "a" in "(a + 2α_{23,23})" (PDF 213) are Latin. Compared on PDF 213 (11),
  where both letters stand in one line.
- The old not-equal sign (an equals sign crossed by a vertical stroke) in (34), (39) and on PDF 220
  is written `\neq`, as `scans.md` says.
- Fraktur 𝔓 (PDF 210, 216), 𝔄 and 𝔅 (PDF 211) → `\mathfrak{P}`, `\mathfrak{A}`, `\mathfrak{B}`.
- "Σ" printed as a Greek capital letter inside a sentence (PDF 214 "(r,s) = Σ g_ik …", PDF 217
  "ds² = Σ g_ik …", "Σ R_ik,rs …") → `\Sigma`. Displays with a big summation sign → `\sum`.
- (25) and (27) are underlined in print → `\underline{…}`.
- Christoffel symbols: `\genfrac{\{}{\}}{0pt}{}{rs}{i}` (PDF 210), `\genfrac{[}{]}{0pt}{}{rs}{k}` (PDF 213).

## Uncertain readings (small digits; reviewer, please check on the scan)

1. PDF 213, table of Γ_{rs,k}: the exponent of ϱ in Γ_{23,1} = ϱ^?(Q+…) is blurred and has a flat
   top like a 3. I read it as 2, as in (10) (Γ^1_{23} = ϱ²(Q+…)), and the text says the two agree.
   It may be 3.
2. PDF 214, the matrix ‖g_ik‖ after (14): the exponents in the entries (1,2) and (2,1) are blurred.
   I read both as 3, which matches the shape better than the 2s of the same matrix. They may be 2.
3. PDF 216, the β′ list: the left-hand superscript of the sixth line reads "(1)", the same as the
   fifth line (β′^{(1)}_{31,31} both times), although its right side has only β^{(2)} and β^{(3)}.
   PDF 217 then sets β′^{(1)} ≡ 0, β′^{(3)} ≡ 0. Transcribed as "(1)". The exponents of m and n in
   the last two formulas (m³, m²n, n²m, n³, mn²) are worn and read as best I could.
4. PDF 213 (11) and PDF 214 (12): the superscripts of the β^{(2)}_{23,23} and β^{(3)}_{23,23} terms
   are blurred, and the subscript of the second β in (11) could be 23,22. I read them as
   (2), (3) and 23,23, which agrees with (21) and with the dφ/ds formula.
5. PDF 211 (7): the subscript of the middle entry, 𝔄_{22}, is worn (it looks like "21" or "91").
   Read as 22, as in (6). The book's 2 has a 9-like shape in subscripts throughout.

## What looks wrong in the original (kept as printed, each with a comment in the file)

- PDF 212: Γ^i_rs = Σ g_ik Γ_rs,k has g with lower indices. The same formula on PDF 213 has g^{ik}.
  A speck over the second Γ is not transcribed.
- PDF 213 (10): Γ^3_{33} = ϱ³(H + …). The table has J in Γ_{33,3}, and the text says the
  leading coefficients agree, so J is expected.
- PDF 213 (11), H line: the bracket has α_{31,12} s, where (13) and (17) have α_{23,12} s.
- PDF 214/215: (15) has (1,3) = α′α‴, but (16) has α′α″ in the entries (1,3) and (3,1).
- PDF 215 (16): no right-hand bar of the determinant is visible. It is set as `\left| … \right.`.
- PDF 219 (29): the second line is R_ik ξ^i ξ^k = 0, where the ellipsoid display has "= 1".
- PDF 219 (32): the first line reads g_ik = 1 + …, with the subscript shaped differently from the
  "ii" of R_ii in (31). g_ii would be expected.
- PDF 219, the determinant for λ: 1 − λα₁₁ in the first row, but 1 + λα₂₂ and 1 + λα₃₃. There is
  also a comma, not a semicolon, after the second entry of the first row.
- PDF 220 (38): both Γs in the bracket read Γ^r_{ik}. Γ^r_{ik} − Γ^r_{ki} would be expected.
  The type is small, so please confirm on the scan.
- PDF 214 (14): "Φ + …. ," and "a″ + b″ϱ + …." have four dots (an ellipsis and a full stop). Kept.
- PDF 216: α′_{31,31} = m²·α_{31,31} + mnα_{31,12} has no n² term. Kept as printed.

## Faint or damaged marks (sensible reading kept, comment in file)

- PDF 210: "Es sind dann": the "d" is blotted.
- PDF 213: "Die Potenz selbst ist": only "i" and "t" are clear.
- PDF 218: "Krümmungsellipsoid": the K is damaged.

## Cross-references

- "vgl. I § 8" (PDF 210) and "(Vgl. I, § 8.)" (twice, PDF 218) point to part I in Math. Ann. 83,
  which is not in this book. They are kept as printed with `<!-- XREF: … not in this book -->`.
- Footnote citations: `<pubtitle>Math. Ann.</pubtitle> 83`, `<pubtitle>Math. Zeitschr.</pubtitle> 6`,
  `<pubtitle>Raum, Zeit, Materie</pubtitle>`.

## Conventions to add

- **ϱ / ρ:** the book prints the curly ϱ (Baule PDF 208–219), so write `\varrho`, like `\varphi`.
  The entries disagree at present (Perron `\rho`, Alexandrow and Baule `\varrho`).
- **Old not-equal sign** (an equals sign crossed by a vertical stroke): write `\neq` (Baule PDF 219, 220).
- **Missing printed label in a run:** when the text cites a display number that the page never
  prints, give the evidently meant display an id, link the citation to it with `text="custom"`,
  and hand-tag the later labels (Baule (28), (30)).
- **Underlined displays:** `\underline{…}` (Baule (25), (27)).
