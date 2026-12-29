# Notes: siegel-1921

Carl Siegel, *Über Näherungswerte algebraischer Zahlen*, printed pages 80–99, PDF 86–105.

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md), the book's conventions.md and
  existing entries (for footnotes holding displays, lemmas, date lines).
- Pass 1: `manifest.md`.
- Pass 2: the whole entry in `source/entries/siegel-1921.ptx`. Prose from `./scan pagetext`,
  checked against the page images. All mathematics read from zooms (300–600 dpi) of every
  display and every dense line. Page comments `<!-- page N (PDF M) -->` at every page turn.
- Added one macro to `source/main.ptx`: `\siegelhouse{#1}` (`\left\lceil #1 \right\rceil`).
- Pass 3: `./scan validate`, clean; every reference has its target.
- Counted the displays on each page against the file (PDF 86–105): they agree.

## Structure

- Opening (before § 1) in `introduction`, with the unnumbered "Satz." as a `theorem`.
- § 1, § 2, § 3 are sections with empty titles. PreTeXt numbers them 1, 2, 3, the same as the page.
- Hilfssatz 1–7 → `lemma`; Satz 1–5 → `theorem`; "Zusatz" → `corollary` titled "Zusatz",
  followed by its argument ("Gilt nämlich …") as plain paragraphs, since no "Beweis" is printed.
- "Beweis zu Satz 1 und 2." → `proof` with title "zu Satz 1 und 2", after Satz 2.
- "Eo ipso ist dann ϱ_ν ≦ m_ν + r_ν." (PDF 92) is the last sentence of the Hilfssatz 4
  paragraph before "Beweis.", so it is kept in the statement.
- Footnote marks 9, 10, 11, 12 are printed inside displays (PDF 92, 92, 92, 95). A display
  cannot hold a footnote, so each `fn` comes right after its display, with a comment.
- Footnotes 5 and 13 contain the numbered displays (18) and (32), and footnote 13 two more
  displays. PreTeXt allows no `md` in `fn`, so these are inline `\displaystyle` math with the label
  written as text. References to (18) and (32) are `xref`s to the footnotes. The cases I.–IV. of
  footnote 15, each on its own line in the scan, run on in the footnote for the same reason.

## Numbering

- (1)–(17): `number="yes"`. (18) is in a footnote, so from (19) on the printed label no longer
  matches PreTeXt's run: (19)–(58) are hand-labelled with `\tag{}`, and referenced with
  `text="custom"`.
- (19) is printed a second time (PDF 101) for the same inequality, now proved. The second copy
  is `\tag{19}` with id `siegel-1921-eq-19-again`. References to (19) point to the first (PDF 92).

## Renumbered divisions

None. § 1–3 become sections 1–3.

Blocks: lemmas and theorems share PreTeXt's counter, so the numbers the build prints may not
be the printed Hilfssatz/Satz numbers (the unnumbered opening "Satz." also gets a number). Every
reference keeps the printed words as link text ("Hilfssatz 4", "Satz 2"), and each block has its
`<!-- Original: ... -->` comment.

## Conventions to add

- **House box ⌈P⌉** (Siegel, PDF 87 on): a box with a top bar and two side strokes around a
  polynomial or number, "das Maximum der absoluten Beträge dieser Koeffizienten und ihrer
  Konjugierten". Written with the macro `\siegelhouse{}` = `\left\lceil … \right\rceil`, which
  is the printed shape.
- **lim with a bar**: overbar → `\varlimsup`, underbar → `\varliminf` (Siegel PDF 98, 100, 102, 104).
- **Upright sans-serif field letter P** (Siegel PDF 98–102) → `\mathsf{P}`.
- **Old ≠** (= with a vertical stroke, which the scan shows like a ‡ or a "+") → `\neq`, following
  scans.md.
- **Siegel's two thetas**: curly ϑ (`\vartheta`) for the quantity of (1), closed θ (`\theta`) for
  the margin α − k·ᵏ√d in § 2. Both are on PDF 99–100.

## For the reviewer: readings to check

1. **Subscripts and exponent digits 2 / 3 / 8.** At this resolution the small 2 and 3 of the
   typeface look almost the same, and the small 3 of the footnotes looks like an 8. The clearest
   case is footnote 3 on PDF 87: it prints "c₂, c₃" with two subscripts that look the same. My readings:
   - PDF 88: `a/c_2` (three times) and PDF 89 `a^ϑ > c_2^{d+ϑ} 3^d c_5^{dr}`. On PDF 89 the subscript
     looks rather like a 3. I read it as 2 so that it matches a/c₂, but c₃ is possible. Please check.
   - PDF 95: the exponent `2^{k-2}` of (m_k + r_k + 1) in the degree of Δ^{[k−1]}. Its last digit
     could also be a 3. 2 fits the run 2⁰, 2¹, … and the bound for t_λ.
   - PDF 92, 95, 97, 101: exponents `2^{β−ν−2}`, `2^{λ−ν−2}` in (20), (31), (47), (48) and the bound
     for ϱ_ν^{(μ)}. The same digit is in the subscript "β = ν + 2" beside them.
   - PDF 98, footnote 13: read as 3 in "< 3", "1 + |β| ≦ 3", "3^a", "3^b", "3^{h_ν}". They look like 8s.
     With 8 the last step 8^{h_ν}(h_ν+1) ≦ 6^{h_ν} would be false.
   - PDF 104, footnote 15 III: "α > 3" (looks like 8).
   - PDF 99: "θ/(8α) = δ" is read as 8. Here the digit is at text size and clearer.
2. **PDF 88: β₁, …, β_n.** The page prints a subscript n. From the context one might expect
   w or dn₀. Kept as n, with no "As printed" comment, because I am not sure it is a misprint.
3. **PDF 93, (23), second line.** It begins with "=" (zoomed at 900 dpi), although
   (m₁+r₁+1)…(m_k+r_k+1) < (d+ϑ)r₁…r_k by (6) would suggest "<". Kept as printed, with a comment.
4. **PDF 91, the sum in the bound for F^{(ν)}_{ϱ₁…ϱ_k}** has upper limit m_ν. (13) sums to ϱ_ν.
   Kept as printed.
5. **PDF 103, the exponent of the second product in the bound for N(ζ₁ − ζ₂)** looks like h with a
   small circle. I read it as h* with a broken star (the first product has h*), with a comment.

## Looks wrong in the original (kept as printed)

- PDF 91: the second line of the bound for R_{ϱ₁…ϱ_k} begins "R_{ϱ₁…ϱ_k}(x₁, …, x_k)| <" with
  no opening bar. I zoomed the margin and nothing is printed there. Comment `As printed`.

## Faint or broken marks (kept at the sensible reading, commented)

- PDF 86, footnote 1: "Mathematische" has a broken h ("Matbematische").
- PDF 93, (22): the closing bracket of Δ^{[0]} is broken and looks like "!".
- PDF 94: the ellipsis in "(m₁+r₁+1) ..(m_k+r_k+1)" shows only two dots.
- PDF 92, footnote 11: no full stop after "die Zahl 1", only a speck.
- PDF 98: the opening parenthesis of the label "(32)" in footnote 13 is not visible. There is also
  a speck before "Grades" in Satz 1.
- PDF 103: the opening bar before N(ζ₁ − ζ₂) is only a speck. It is supplied, since |N(…)| is
  meant (cf. (55)).
- PDF 103, footnote 14: the mark between the formulas for x_ν and y_ν is read as a comma.
- PDF 104, Satz 4: a speck in "V·(x, y)", not transcribed. PDF 102: a dot over ζ₂ in (55), not
  transcribed.

## Other choices

- The house box ⌈P⌉ is written `\left\lceil … \right\rceil` (via `\siegelhouse`), which is the
  printed shape. In modern notation it is the "house" of an algebraic number.
- The constants c₁ … c₂₄ follow the run that the footnote announces ("c₂, c₃, …"). Where a subscript
  was hard to read, I chose the reading that keeps the run (see 1 above).
- `\doteq` for the dotted equals sign in "≐ 2√2/3" (PDF 88).
- In footnote 1 the dissertation title *Approximation algebraischer Zahlen* is a `pubtitle`,
  being a separately published work, and so is *Mathematische Zeitschrift*. In footnote 8,
  *Math. Zeitschr.* is a `pubtitle`.
- The date line "(Eingegangen am 2. 1. 1921)" has no full stop on the page. Kept that way.
- I did not build HTML or PDF (left to the worker and reviewer).
