# Notes: hilb-1921

Hilb, Lineare Differentialgleichungen unendlich hoher Ordnung … (2. Mitteilung), printed
pages 16–30, PDF 22–36. Whole article from the heading on PDF 22 to "(Eingegangen am 19. 2.
1921.)" on PDF 36. Perron's article ends on PDF 21 and the next entry begins on PDF 37, so
these pages hold no neighbouring text.

## What was done

- Pass 1: read all 15 pages with the OCR beside them. Manifest in `manifest.md`.
- Pass 2: the prose comes from the OCR, checked against the page images. Every display was
  read from 300 to 600 dpi zooms (in `zoom/`). There are 97 numbered displays, (1)–(97), and
  the file has 97 `md`, checked page by page against the list in the manifest. Satz 1 and
  Satz 2 are `theorem`s. There are 8 footnotes.
- Macro added to `source/main.ptx`: `\hilbbr` (Hilb's square-bracket binomial
  `[i-1 over p]`).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Kapitel I | section 1 | hilb-1921-kapitel-1 |
| Kapitel II | section 2 | hilb-1921-kapitel-2 |
| § 1 (in Kapitel I) | subsection 1.1 | hilb-1921-kapitel-1-paragraph-1 |
| § 2 (in Kapitel I) | subsection 1.2 | hilb-1921-kapitel-1-paragraph-2 |
| § 1 (in Kapitel II) | subsection 2.1 | hilb-1921-kapitel-2-paragraph-1 |
| § 2 (in Kapitel II) | subsection 2.2 | hilb-1921-kapitel-2-paragraph-2 |

The article never cites its own Kapitel or §. Every "Kap." and "§" in it points to the first
Mitteilung (Math. Ann. 82).

## Conventions to add

- **Hilb's ν/r index**: there is only one glyph for the index of h_ν, α_{kν}, x^{ν−1} in (2),
  (5), (26), (28), (30), (90)–(93), and for E_{n+kν} in (68)–(71). Zoomed at 600 dpi on PDF 22
  ("ν=1" under the sum in (2)), PDF 26 and PDF 31 ("(ν = 1, 2, …, n)"), it has the same shape
  as the plainly Greek ν beside μ in (40) on PDF 28: a pointed bottom and a hook at the upper
  left. Following the settled ν rule, it is written `\nu` everywhere. A reviewer may want to
  confirm that Hilb meant Latin r nowhere (the OCR guessed "r" in places).
- **Hilb's bracket binomial** `[a over b]` is written `\hilbbr{a}{b}` (macro in main.ptx).
- **ϱ (rho)**: Hilb prints the curly ϱ (written `\varrho`), in (35) and in e^{2π√−1 ϱ_σ}.
- **κ**: Y_κ, γ_{p+κ}, T_{p+κ} use a small κ that looks like ×; written `\kappa`.
- **Overlined lim** (lim with a bar above, as in (9), (13), (48), (50), (57), (59), (86)): written
  `\varlimsup`.
- **"Not equal" sign**: printed as "=" crossed by a vertical stroke (PDF 25, 26, 28, 33),
  written `\neq`. Each place has a comment.

## Looks wrong in the original (kept as printed, each with an `As printed` comment)

Each one was confirmed on a 600-dpi zoom:

- PDF 29, (49): `f^{(l-1)}(z)`, where (20) has `(x)`. The letter is clearly the page's z.
- PDF 29, (53): `+ z φ(z)` without the index k (the left side has φ_k(z)).
- PDF 32, (74): the upper limit of the sum is p. (75), (76) and (78) have n.
- PDF 34, (85): the lower limit of the first sum is printed "l+1", not "l=1".
- PDF 35, (92): `\sum_{ν=1}^{∞} α_{kν} z^{k-1} = h_ν(z)`. The index under the sum is ν, but the
  power z^{k−1} calls for k = 1.
- PDF 35, (93): `\sum_{k=1}^{p+1}`, but the summand runs over ν.
- PDF 36: "eliminiert man die γ_ϱ" (subscript ϱ), where γ_σ is meant.

Kept with no comment, since they may be the author's own:
- PDF 26, condition under (32): "(l = 1, 2, …, δ_pp = 1, …)". The range of l has no final p.
- PDF 29: "beschränkten vorderen Reziproken Ψ(x, y) und damit auch die von Φ(x, y)". Elsewhere
  Ψ is the *hintere* Reziproke.
- PDF 32, (71): the second sum has no upper limit (∞ in (70)).
- PDF 35: "die Differenz der Wert im Endpunkt" (for "Werte").
- PDF 30, (56): `\frac{d}{dx} z^k + z^{k+1} = z^{k+1}` (d/dx, as printed).
- PDF 36: `|c^{σ}_{s1}|` has no parentheses round σ, though (97) has `c^{(σ)}_{s1}`.

## Faint or broken marks (read sensibly, with a comment)

- PDF 28, text after (41), and (43), (44), (76), (77), (95): in e^{2π√−1 ϱ_σ} the factor ϱ_σ is
  set a little lower than 2π√−1. It is taken as part of the exponent (it is the monodromy
  factor).
- PDF 30, Kapitel II heading: the mark after ξ₂ is a faint point; read as a comma.
- PDF 33, (80), row 2, column 3: the first digit of the subscript is broken; read as c^{(2)}_{21}.
- PDF 27, footnote 5: "1, § 62, 69 u. 78". At 600 dpi the sign is §, not "S".
- PDF 28, footnote 7: "|z| < q". A speck lies on the closing bar.

## Footnote marks printed twice

- PDF 27: mark 5) appears at "genügen" and again at "allgemeine Integral", with one footnote 5.
  The note is attached at the first mark, and the second is a comment.
- PDF 33: mark 7) at "Wir machen jetzt die Annahme" (before c')). There is no footnote on
  that page. Footnote 7 is on PDF 28, at the mark before Annahme c). The second mark is a
  comment.

## Judgments for the reviewer

1. **Annahmen a), b), c), c') as paragraphs, not blocks** (PDF 23, 27, 29, 33). Each is an
   italic statement with a run-in label inside the running argument. I did not use
   `assumption` blocks, which would print "Assumption N" and share a counter with Satz 1 and 2
   (Satz 1 would then print as a higher number). Each is a `p` with an id. The statement is in
   `<em>`, mathematics and equation numbers upright as printed. References "Annahme a)" are
   `xref text="custom"`. If the reviewers want axiom-like blocks here, change these four.
2. **Footnote 8 is on the § 2 heading** (PDF 34). It is moved to the first words of the
   division ("Wir versuchen"), with a comment.
3. **(95)** is printed on one line that runs into the margin (PDF 35). It is set on two lines
   plus the condition line, to keep the PDF from clipping it.
4. **Determinant (97)** has an empty middle row with no dots (PDF 36). It is kept empty.
   Columns: T₁ … T_p T_{p+κ} above c^{(1)}, (empty), c^{(p)}, c^{(p+κ)}.
5. **a vs α**: α_{kν} in (2), (91), (92) (Greek, by shape, open fish-loop); a_{ik}, a_{kl} in
   (10), (15), (18) (Latin, closed bowl), per the conventions' a/α rule.
6. **ψ vs Ψ**: lowercase ψ_{ik}, ψ_{kl}, ψ_{n+ik} for coefficients in (14), (15), (16), (64);
   capital Ψ for the forms and functions.
7. Cross-entry references: footnote 2's "die unmittelbar folgende Arbeit Perrons" is
   `xref` to perron-1921-2, and "meine dritte Mitteilung" is `xref` to hilb-1921-2. Every
   "I …" reference (equations, pages, Kap./§ of the first Mitteilung, Math. Ann. 82) has an
   `XREF ... not in this book` comment.
8. Page comments use the plain printed numbers, "page 16 (PDF 22)", as perron-1921 does,
   although no number is printed on the first page.
