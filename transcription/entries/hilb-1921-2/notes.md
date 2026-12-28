# Notes: hilb-1921-2

Emil Hilb, "Lineare Differentialgleichungen unendlich hoher Ordnung mit ganzen rationalen
Koeffizienten. (3. Mitteilung.)", printed pp. 43–52, PDF 49–58. The entry fills PDF 49 from
its heading and ends on PDF 58 with "(Eingegangen am 19. 4. 21.)"; van der Corput begins on PDF 59.

## What was done

- Pass 1: OCR text of PDF 49–58 read beside the page images; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked against 300-dpi zooms of every paragraph; all mathematics
  read from zooms (600–900 dpi where subscripts were dense: (2), (9), (10), (12), (16), (20),
  (26), (27), (35), (39), (42), Satz 2). Zooms are in `zoom/`.
- Pass 3: `./scan validate`: clean; every reference has its target (including
  `hilb-1921-eq-55` in the second Mitteilung).
- Displays per page (page vs file): 49: 2, 50: 6, 51: 9, 52: 6, 53: 3, 54: 5, 55: 2, 56: 8,
  57: 3, 58: 4. Total 48, all present. Footnotes: 3.

## Structure

- Opening text before § 1 → `introduction`; § 1 and § 2 → sections 1 and 2 (`hilb-1921-2-paragraph-1`, `-2`), titles as printed without the final stop.
- The unlabelled italic statement on PDF 50 ("Ist (2) … der Klasse q.") is a `theorem`
  (`hilb-1921-2-satz-einleitung`) under the standing rule. Because of this, PreTeXt numbers it Theorem 1, and
  **Satz 1 and Satz 2 print as Theorem 2 and 3** (PDF 53). References "nach Satz 2" (PDF 55) keep the printed words as
  custom xref text. "Satzes der Einleitung" (PDF 57) is an xref to the unlabelled theorem. Reviewer: check whether the book
  wants another way to keep the printed Satz numbers.
- (1a) is hand-tagged `\tag{1a}`; (1)–(42) otherwise run with `number="yes"`. (32) and (34) are two-line displays, numbered on the first `mrow`.
- Byline and printed title (with full stops) are kept in comments.

## Renumbered divisions

None (§ 1, § 2 are sections 1, 2).

## References

- "zweiten Mitteilung" (PDF 49) → xref to `hilb-1921`; "II, (55)" (PDF 56) → xref to `hilb-1921-eq-55`.
- "die unmittelbar vorhergehende Arbeit Perrons" (fn. 1, PDF 49) → xref to `perron-1921-2`.
- Perron, "Über Summengleichungen …", Math. Ann. 84, S. 1 (fn., PDF 53) → xref to `perron-1921` on the title, plus `<pubtitle>Math. Ann.</pubtitle>`.
- First Mitteilung (Math. Ann. 82, not in this book): "Kap. I § 1" (PDF 50), "I § 1" (PDF 51), "I, S. 11 (59)", "I, S. 15" (PDF 51): printed words plus XREF comments.
- H. v. Koch, Arkiv för Mat., Astr. och Fys. 15 (1921) (fn. 1): `pubtitle`; the article title is left as plain text.

## Glyph judgments (for the reviewer)

- **Upright A** (PDF 52–53): the reciprocal "Reziproke A" in (20)–(23) and in ΓA, AΓ₁ is an upright capital A with a crossbar, plainly different from the italic A of A_{μ+n}. Written `\mathrm{A}`. It could be meant as Greek capital Alpha. The rendering is the same either way.
- **≠**: the old sign printed like "+" with a vertical stroke ("a₁ + 0", "i + l", "f(x) + 0") is written `\neq` (scans.md).
- **α** (PDF 54): in "y e^{αx}, wo α" the letter is the open, round α, unlike the closed bold a of a_k. Also α in the condition label (α) on PDF 58.
- **ϑ** in (16) (PDF 52): curly theta, `\vartheta`.
- **ε** (PDF 52): `\varepsilon`.
- **ν**: the summation index in (2), (25) and the L-displays on PDF 56 is written `\nu`, per conventions.
- (9) PDF 51: the last subscript digit in ζ_{k+i-1} is narrow like the 1s of "i=1". It is read as 1, matching (8).
- (35) PDF 56: denominators read as dz (the letter matches z in "zφ(z)", not the x of x₀).
- (27) PDF 54: g^{(p)}_{k+p}(x), argument x without subscript, as printed (the other terms have x₀).
- Overlined lim written `\varlimsup_{i \to \infty}`, as in hilb-1921.

## Faint or damaged marks (kept at their sensible reading, with comments)

- PDF 50: "Spezielle" in the § 1 title has a broken first e.
- PDF 50: a white spot covers "erlaubte Systeme". It is read as "erlaubte" (the word is printed whole on PDF 51).
- PDF 54: the minus in f^{(j−1)} of (26), line 1, is broken into two short dashes.
- PDF 56: a white spot covers the end of "verschwinden.".
- PDF 57: the 0 of the second "f(x) ≡ 0" is worn.
- PDF 55: in "|z| = q" the bars are faint but present.

## Looks wrong in the original (kept as printed)

- (12), PDF 51: the middle term ends x_i y_k. Multiplying (11) by (10) gives x_i y_l. Zoomed at 900 dpi: the subscript is the short k, not the tall l. Comment `<!-- As printed -->` added.
- PDF 55: "Gleichungssytems" (for Gleichungssystems). Comment added.
- (42), PDF 58: there is no "+ … +" between H_{k2}ξ₂ and H_{ks}ξ_s, unlike (38). Zoomed: none printed. Comment added.
- PDF 56: in "dφ(z)/dz + zφ(z) − F_{0,s}φ(z) = φ₁(z)", φ is written where φ₀ seems meant. This is possibly the author's notation, so it has no comment and is only noted here.
- PDF 56: "kein für z ≦ q reguläres Integral" has no absolute-value bars, unlike everywhere else. Kept as printed, without a comment.
- PDF 50: "Σ|ζ_i²|" has the square inside the bars, kept as printed. Beside it is Σ|y_i|².

## Conventions to add

- The old not-equal sign ("+" with a vertical stroke) → `\neq`.
- The overlined lim → `\varlimsup_{i \to \infty}` (Hilb's two entries use it; Perron's uses `\limsup`).
- The upright capital A beside italic A in Hilb → `\mathrm{A}`.

## Advice for the authors

None.
