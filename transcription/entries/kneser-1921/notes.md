# Notes: kneser-1921, "Untersuchungen zur Quantentheorie" (H. Kneser)

PDF pages 283–308, printed pages 277–302. File: `source/entries/kneser-1921.ptx`.

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry, from the heading on PDF 283 to
  "(Eingegangen am 22. 7. 1921.)" on PDF 308. Prose from the OCR checked line by line
  against 300-dpi zooms of the page; all mathematics read from zooms (600–1200 dpi for
  subscripts, accents and look-alike letters). A page comment marks the start of each
  printed page.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays counted page by page against the scan; the file has the same number on every
  page (PDF 285: 7, 286: 6, 287: 6, 288: 8, 290: 3, 291: 5, 292: 3, 293: 4, 294: 1,
  295: 4, 296: 6, 297: 3, 298: 5, 299: 3, 301: 1, 302: 2, 303: 3, 304: 5, 305: 2, 306: 4,
  307: 1).
- No macros added to `main.ptx`. No figures.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| I. (Besondere Quantenvorschriften) | section 1 | kneser-1921-teil-1 |
| II. (Allgemeine Quantenvorschrift. Eindeutige Integrale) | section 2 | kneser-1921-teil-2 |
| Anhang (unnumbered) | section 3 | kneser-1921-anhang |
| § 1 – § 6 | subsections 1.1 – 1.6 | kneser-1921-art-1 … art-6 |
| § 7 – § 9 (numbering runs on through the article) | subsections 2.1 – 2.3 | kneser-1921-art-7 … art-9 |

The `-art-N` ids let `porism.section-number="printed"` show "§ N". Every printed
reference to a § is an `xref` with the custom text "§ N"; "vgl. Anhang" points to
kneser-1921-anhang. The Einleitung is an untitled `introduction` (as in jung-1921), its
heading recorded in a comment.

## Conventions to add

- **Ring accent** over q, p, P (initial values, "Singularitäten"): `\mathring{q}`.
- **Old not-equal sign**, printed like a + with a stroke ("k + i", "i + k", "μ + 0";
  PDF 287, 292, 296, 303): `\neq`.
- **Italic capital Greek** Φ, Ψ, Π (PDF 297–306): plain `\Phi`, `\Psi`, `\Pi`.
- **Fraktur** in this article: 𝔖, 𝔑, 𝔊, 𝔉, 𝔘, 𝔅, ℭ, 𝔇 and labels 𝔄–𝔈, all `\mathfrak{…}`.
  𝔊 (PDF 295, zoomed) has the hooked top and right stem, unlike the 𝔖 of PDF 284.
- **Labelled statements** (Kneser's prescriptions (𝔄)…(𝔈)): a `p` with an `xml:id`, the
  label as `<m>(\mathfrak{A})</m>` at its start, the italic statement in `em`; cited by
  `xref text="custom"` with the label. They are not theorem-like blocks (PreTeXt would add
  "Principle 1" before the label). The same treatment was used for the italic,
  unheaded statements of the ergodic and adiabatic hypotheses and the final prescription
  of § 9. A reviewer may prefer `principle`/`hypothesis` blocks; the choice should be one
  for the whole book.
- **Repeated footnote marks** (a later mark pointing to an earlier footnote, e.g.
  "Schwarzschild³)" on PDF 294): `<xref ref="…-fn-3" text="custom">3)</xref>` with a comment.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 286, (3'): `\dot q_i = H_{r_i}` — the subscript is an r (zoomed at 600 dpi); H_{p_i}
  expected.
- PDF 287, after (6): "den \frac{n·n−1}{2} Differentialgleichungen" — no brackets; n(n−1)/2.
- PDF 288, (7): first fraction in the bracket has numerator H_{p_k p_l} (both p, zoomed at
  1200 dpi); the derivative of H_{q_k}/H_{p_k} by p_l would give H_{q_k p_l}. The last
  fraction prints "H_{pk p_l}" with the k on the line; set as a subscript.
- PDF 288, display after "Jetzt ist": last factor H_{p_k}/H_{q_k}(k) after a minus sign;
  the argument needs −∂p_k/∂q_k = +H_{q_k}/H_{p_k}(k). Letters read at 1000 dpi; a reviewer
  should look again (p/q in this bold type differ only by the tail).
- PDF 291: "Setzt man q_i = q_i" — no ring on the second q_i (900 dpi).
- PDF 291: "Die Elemente des linken unteren Teilquadrates" is printed twice in successive
  sentences; the second may have been meant as another block. Author's text, no comment
  in the file.
- PDF 292: "die Werte Q_i = a" — a without subscript, then "a_i + m_i".
- PDF 292: "R_i − Q_i| < M" — no opening bar.
- PDF 293: "rellen" for "reellen".
- PDF 294: "m_1𝔑'_1 + … + m_{s'}𝔑_{s'}" — no prime on the last 𝔑 (zoomed).
- PDF 295: in "P_i = Σ_{i=1}^{s} α_{ik} P''_k" the sum is printed with index i = 1, though it
  runs over k (comment in file).
- PDF 295: "Q'_k = Σ α_{ik}Q_i + C_k" although C_k was defined as Σ α_{ik}Q_i − Q'_k (sign);
  author's text, no comment.
- PDF 296: "∂/∂Q''_i Σ_l ∂φ_l/∂P''_k" — no ψ_l in the sum on the right.
- PDF 298: Lagrange bracket, first term ∂p_l/∂w_i · ∂q_k/∂w_k — the q's subscript looks like
  k (tiny, 1200 dpi); ∂q_l/∂w_k expected.
- PDF 305: "quantentheoretische erlaubte Zustände" for "quantentheoretisch".
- PDF 284: "q_{ +1}" with the i of the subscript missing (blank space); **supplied** as
  q_{i+1} with a comment, since the sequence forces it.

## Glyph judgments a reviewer should check

- PDF 296: the letter differentiated in "∂?_i/∂Q''_k = 0" and "∂?_i/∂P''_k = 1 oder 0" has,
  at 900 dpi, the closed loop of this page's φ rather than the open cup of its ψ, so it is
  written `\varphi`; the argument (P'_i = ψ_i, then ψ_i = P''_i + a_i) needs ψ. Comments in
  the file. **This changes the mathematics: please look.**
- PDF 285, (2b'): the last λ_i has a faint top stroke that at 300 dpi looked like a dot
  (λ̇); at 590 dpi it is a plain λ. Written λ_i.
- PDF 291: the p_l in the long display carry no ring (1200 dpi), although S = S(q, p̊);
  written as printed.
- PDF 293: 𝔑_i = Σ α_{ik}𝔑'_k — read as Greek α (round, open loop, like the α of
  α_1, …, α_n), per the book's a/α rule.
- PDF 304: upper limit of the inline Σ m_k 𝔑_k is a blot; read as n, as in the display just
  above (comment in file).
- PDF 283, footnote 2: "S. 48?f." — the third digit is broken (only a hook like the tail
  of a 9); read as 489 with a comment. A citation page number, not mathematics.

## Faint or broken marks kept at their sensible reading (no question raised)

"Sommerfeld" with a broken d (PDF 284); "Potenzreihen" (287); q_n whose tail looks like
σ/a (288); "geschlossen" (289); p_k with a blotted k (291); "bewiesen," — speck read as a
comma, and a speck after "128" (fn 7, 292); "Quantenvorschrift" with a damaged n in the
§ 6 heading (296); "statistisch" with a damaged a (296); "gewisse" (301); "worin" (303);
"veränderlichem" printed like "veränderlichum" (306); "behauptet", "erreichbar" (307);
a broken + in the d/dt display (298) and a speck before − (305).

## Other judgments

- The label (𝔄) and (ℭ) are printed twice, once beside each page's part of the statement
  (PDF 289/290, 296/297); transcribed once, recorded in a comment.
- (10) labels the whole block of series on PDF 304 but is set beside the two Φ lines; the
  `\tag{10}` sits on the line Φ = Φ₀ + μΦ₁ + …; the H lines are in the same display.
- (6): the two-line display carries its `\tag{6}` on the second line (the label is printed
  beside the first line, PDF 287).
- The three-line display "H_{q_i} + … = 0 (i = 1, …, n), H_{q_i q_k} + … = 0 (i = 1, …;
  k = …)" is one `md` with the range on its own row, as printed.
- Footnote 3 prints "1916, S 548f." without a period after S; kept.
- Volume numbers in footnotes are bold in print; set plain, as the other entries do.
- "parallele Grade" (PDF 301) and "Variable" (§ 2 heading) are the author's spellings; kept.
