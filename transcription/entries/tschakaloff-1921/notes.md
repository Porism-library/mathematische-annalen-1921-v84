# Notes: tschakaloff-1921

Ljubomir Tschakaloff, "Arithmetische Eigenschaften der unendlichen Reihe … (2. Abhandlung.)",
printed pages 100–114, PDF 106–120. The whole entry is transcribed, from its heading (top of
PDF 106) to "(Eingegangen am 16. 12. 1920.)" (PDF 120). The next entry starts on PDF 121.

## What was done

- Pass 1: read every page image beside the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against zooms at 300–600 dpi (the scan is
  blurred and heavily inked, so I checked every line); every formula read from zooms.
  Line-end hyphenations joined (Irrationalität, Methode, Folgerungen, Koeffizienten,
  Generalnenner, ihrerseits, Gleichungen, Voraussetzungen, …). "Minimal- und Maximalwerte"
  keeps its hyphen, as it does mid-line.
- Pass 3: `./scan validate` is clean, and every reference has its target. The one warning on
  the first run (a title with math and no short title) was fixed with a `shorttitle` (plain text,
  not printed in the original).
- Displays: 87 `md` in the file, the same as my count of the pages (106: 2, 107: 7, 108: 4,
  109: 8, 110: 8, 111: 7, 112: 5, 113: 4, 114: 8, 115: 7, 116: 9, 117: 4, 118: 6, 119: 6, 120: 2).
- No figures, no macros added.

## Structure and numbering (judgments to check)

- **Equation labels are all written by hand (`\tag`).** The article keeps the first paper's
  numbering ("§ 1" is the first paper's § 1, PDF 108), so its Arabic labels start at (7).
  Roman (I)–(IV) come first. (18′) is `\tag{18'}`. In a display of several lines the label
  sits on the line where the page prints it, and the `xml:id` is on that `mrow`.
- Opening text with Satz I → `introduction`; § 1–§ 5 → sections with `<title/>`.
- Satz I, Satz II → `theorem` with titles "I", "II". No "Beweis" is printed, so the proofs are
  plain paragraphs.
- The two numbered definitions "1." and "2." (PDF 107) → `definition` blocks (rule: an unheaded
  statement keeps its block); cited as "Definitionen 1. und 2." with custom xrefs.
- The italic conclusions labelled (A) (PDF 110) and (B) (PDF 111) in the left margin, cited as
  "Schlußfolgerungen (A) und (B)" → `claim` titled "(A)", "(B)". Each claim takes in the line
  that opens it ("Zusammengenommen folgt aus 3. und 4., daß" / "Aus 5. a), b), c), d) folgt,
  daß"), which the page also sets in italics (except "5. a), b), c), d)", which is upright).
- Points 1.–5. of § 2 with their a)–d), and cases 1.–3. in § 5, are paragraphs with the printed
  numbers. "Punkt 4" and "S. P. 3, b" link to the paragraphs `tschakaloff-1921-point-4` and
  `tschakaloff-1921-point-3b`.
- The list of exponents t, u, v_h, v, w_h (PDF 115) uses ditto marks; it is an aligned
  display with `\text{''}` for the dittos, as doetsch-1921 does.
- The rows of dots in the determinant Δ (PDF 116) are `\cdots` in each column.
- Footnote marks printed at the end of a display (4), PDF 116, and 6), PDF 119) are placed
  right after the display, since PreTeXt allows no footnote inside `md`. The footnotes are printed 1)–6).
- Hermite's title „Sur la fonction exponentielle“ → `<q>`. Footnote titles → `pubtitle`.
- References to the first paper (its § 1, formulas (6) and (5′), p. 70, its main theorem)
  carry `XREF` comments saying they are outside the book (Math. Ann. 80, S. 62–74).

## Renumbered divisions

None. § 1–§ 5 are PreTeXt's sections 1–5.

## Glyph readings

- a and α: told apart by shape throughout (heavy italic a vs light open α). α (without
  subscript) on PDF 112 is the largest |α_k|.
- t, u, v, v_h, w_h (PDF 115–117): Latin, as a run t, u, v, w (per conventions). v also
  appears in μ − v, s^v, footnotes 3) and 4).
- Rho is the curly ϱ → `\varrho`; phi → `\varphi`; Φ, Ψ, Θ, Δ (italic capitals) → plain `\Phi`,
  `\Psi`, `\Theta`, `\Delta`.
- Old not-equal sign (=|=) → `\neq` (PDF 106, 107, 118).
- Summation index ν (title, (I), (III), (23), …): Greek ν, per conventions.

## Faint or broken marks (kept at the sensible reading, each with a comment)

- PDF 108: |n| > 1, the left bar is not printed and the right bar is faint.
- PDF 108: a speck over the c of "exp. c_k".
- PDF 110: the f of the first "min exp. f_k" looks like a t.
- PDF 113: "|r| > 1" at the start of a line, left bar not visible.
- PDF 114: the label "(16)" and the φ of "φ_i(a^kα_h)" are partly lost in the inner margin.
- PDF 115: a speck in "m μ·(μ−1)/2" of (18), not transcribed. The dot in "(μ − v)·σ" is
  clear and is kept as `\cdot`.
- PDF 115: footnote 3) "vorausgesetzt": the a is blurred and looks like n.
- PDF 117: a speck after λ in "λ ≦ k ≦ n".
- PDF 119: the numerator of 3/2 in the last exponent of the last display is worn.
- PDF 120: the sign before "rat. Zabl." (second line of the first display) shows as a dash
  with a faint mark below it. The plus signs on this page have broken vertical strokes, so I read it
  as +. It does not change the argument (the sum is a rational number either way), but a reviewer may
  want to look: PDF 120, about y = 255 in the page image.

## Unreadable

- PDF 120, first display, exponent of the sum: the fraction in "(k + ?)ν" cannot be read.
  Supplied as 3/2, which (III) with h = 2k+1 and x = εa^{-k-3/2} requires. The `UNREADABLE`
  comment is kept.

## Looks wrong in the original (kept as printed, with "As printed" comments)

- PDF 114, the chain for φ_i(a^kα_h), first line: the second factor is printed
  (a^kα_h − α_i), the same as the first factor. By the definition of φ_i (PDF 108) it should be
  (a^kα_h − aα_i). Zoomed at 600 dpi: there is no a before α_i.
- PDF 120, "rat. Zabl.": the letter has a closed bowl (b) at 600 dpi, unlike the open h of
  "Zahl" two lines below. I kept it as "Zabl" with a comment. If a reviewer judges it a filled h,
  it should be "Zahl".
- PDF 109, point 3 b): "homogen in bezug auf α_1 α_2, …, α_m", with no comma after α_1
  (zoomed). Kept, with a comment.

Kept as printed with no comment, since each may be the author's own usage:
- "f(0) = f_1(0) = …" in 5 a) (PDF 110) has no subscript 0 on the first f.
- "Ferner ist für λ ≦ k ≦ n" (PDF 110) after "Es sei λ < k ≦ n".
- "k = 0, 1, … λ" and "k = μ, μ+1, … λ" have no comma before λ (PDF 109).
- "Summe (14)" (PDF 117) where the neighbouring sentences say "Summe (15)".
- "den entsprechenden Minimal- und Maximalwerte" (PDF 110).

## Conventions to add

- Old not-equal sign (=|=): `\neq` (already the practice in other entries; not yet in
  conventions.md).
- Curly rho ϱ (Tschakaloff, Siegel): `\varrho`.
- Ditto marks in a display: `\text{''}` (doetsch-1921 and this entry).
- An equation run that continues an earlier paper's numbering (first label (7)) is
  hand-labelled throughout.
