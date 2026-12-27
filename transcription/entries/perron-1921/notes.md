# Notes: perron-1921

Oskar Perron, *Über Summengleichungen und Poincarésche Differenzengleichungen*, printed
pages 1–15, PDF 7–21. The whole entry is transcribed, from the title to "(Eingegangen am
15. 2. 1921.)", into `source/entries/perron-1921.ptx`. `./scan validate`: clean, and every
reference has its target.

## What was done

- Pass 1: read the OCR text of PDF 7–21 and each page image, and wrote `manifest.md`.
- Pass 2: took the prose from the OCR, checked against 300-dpi zooms of every page (two
  or three zooms per page). Read all mathematics from the zooms, going to 600 dpi for the
  relation signs that were in doubt, the old ≠ sign, damaged labels and words.
- Pass 3: `./scan validate` is clean. Counted the displays on each page against the file.
  All agree: 3, 11, 7, 6, 9, 10, 10, 4, 11, 8, 9, 7, 7, 7, 8 for PDF 7–21.
- Structure: `introduction` (the opening paragraph), five `section`s (§ 1–§ 5, which
  PreTeXt numbers 1–5 as printed), three `theorem`s (Satz 1–3), and six footnotes. The
  arguments after Satz 1 and in § 4 carry no "Beweis" heading, so they stay plain
  paragraphs.

## Numbering of displays (reviewer please check)

(1)–(5) are `number="yes"`. The next display prints **two labels side by side, "(6) (6a)"**
(PDF 8), so it is hand-labelled `\tag*{(6) (6a)}`. After that, PreTeXt's counter stands at
5 and would print (7) as "6". For this reason **every label from (5a) on is written by hand**
(`\tag{7}`, …, `\tag{49}`, and also `\tag{5a}`, `\tag{2a}`, `\tag{3a}`, `\tag{7a}`, `\tag{8a}`,
`\tag{1a}`, `\tag{32a}`, `\tag{32b}`). All references to equations are `xref text="custom"`
with the printed label. The ids are `perron-1921-equation-N`, and (6)(6a) is
`perron-1921-equation-6`. Each labelled equation is a separate `md`, so that no `\tag`
ever shares an alignment with an unnumbered line.

## Judgments a reviewer should check

1. **Old "ungleich" sign, written `\neq`.** At (10), (21), (23), in the conditions of Satz
   2, and in Satz 1's "a_0 ≠ 0" (PDF 10, 11, 12, 13, 19), the page prints a sign that
   looks like "+" even at 600 dpi (`zoom/p10b.png`). Read as "+", the formulas mean
   nothing: the text says that (10) is required "damit … die (μ+1)-te Unbekannte x_μ
   wirklich vorkommt". It is the period's "=|=" sign for ≠, its bars merged in the print.
   Each place has a comment. This changes the mathematics, so please confirm.
2. **ϑ written `\theta`.** Perron's theta is plainly the open, curly ϑ (PDF 7, 8, 10, 11,
   12, 13, 14, 15, 17, 19). The book convention says to write `\theta, not \vartheta`, and
   I followed it. The convention was read from other articles, though, and seems to assume
   a closed θ. A reviewer may want `\vartheta` for this article (see "Conventions to add").
3. **ϱ written `\rho`** (Satz 1, PDF 10): the curly rho is set in its plain, standard form.
4. **ν (convention not settled: flag each).** Every ν in this entry is the summation or
   second index beside μ (a_{μν}, Σ_{ν=0}, x_{μ+ν}, k'_ν, x_{νλ}). That is on every page,
   PDF 7–21. At 300–600 dpi the glyph has a pointed bottom. The entry has no italic v
   anywhere, so all are written `\nu`.
5. **α in § 5 (PDF 20–21)** is Greek: fish-shaped, distinct from the italic a that is
   beside it in (47) and in F(z) on PDF 21 (`zoom/p20b.png`).
6. **κ** in the sums of PDF 8–9 is written `\kappa`.
7. **Page references.** "Seite 9 unten, 10 oben" (PDF 17) is an `xref` to the paragraph
   `perron-1921-p-abschaetzung-seite-9`, which holds the estimate on printed pp. 9–10 (PDF
   15–16). The three later "(wieder analog wie S. 9, 10)" (PDF 17) are inside displays, so
   they stay `\text{…}` without a link, with a comment.
8. **Italic claims in running text** (PDF 9 "so ist diese mit (1) insofern äquivalent …";
   PDF 15 "Wenn die Zahl ζ …"; PDF 18 "Wenn eine Lösung von (22) …") are `em` around the
   word runs, with the math and the references outside the `em`. "genau eine" inside the
   PDF 15 claim is also letterspaced in the print. That is not marked.
9. **Paragraphs.** Text resumed flush left after a display is the same paragraph; an
   indented line begins a new one.
10. **The system with factors** (PDF 14) is an `array{rl|l}`, with the vertical rule
    before the factors δ. Its dotted row is written as `\cdots` runs. The dotted rows
    of the matrices (PDF 18) are written as `\cdot`s. Both are typographic approximations.
11. **Byline.** "Von Oskar Perron in Heidelberg." → `<author>Oskar Perron</author>`. "in
    Heidelberg" is kept in a comment.
12. **Footnotes.** Journal names are `pubtitle`; the article titles are plain text, since
    the print has no quotation marks. The bold volume numbers (140, 26, 8, 137, 136) are
    not marked (typography). The citation separators " – " are `<ndash/>`.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 8, end of the identity after (3a): "(wegen (6));". The closing parenthesis of "(6)"
  is broken.
- PDF 10, Satz 1 solutions display: the commas are broken. It reads
  ρ^ν, νρ^ν, …, ν^{m_λ−1}ρ^ν.
- PDF 10, footnote 3: "Schürer". The second e has lost its crossbar and looks like "Schürcr";
  the text above prints "Herr Schürer".
- PDF 13: "transformierte" has a broken r (looks like "transfoımierte").
- PDF 16: the label "38)" is printed without its opening parenthesis. The label is
  given as (38).
- PDF 20, footnote 6: the volume "136" has a blotted last digit.

## Looks wrong in the original (kept as printed)

- PDF 20, Satz 3: "in σ **Klcssen** zerfallen" ("Klassen"). At 600 dpi the letter is a
  clear c (`zoom/p20c.png`).
- PDF 15, (35): "z_μ = |x_μ − y_μ| ≦ C ζ_2^μ". The print has no bars around z_μ
  (`zoom/p15c.png`). Since z_μ = x_μ − y_μ, one would expect |z_μ|.

## Unreadable

Nothing.

## Renumbered divisions

None (§ 1–§ 5 are sections 1–5).

## Conventions to add

- **Old ≠ sign**: the "ungleich" sign, printed like "+" (Perron PDF 10–13, 19), is
  written `\neq`.
- **θ / ϑ per article**: Perron prints the curly ϑ throughout. Either confirm `\theta`
  for the whole book, or allow `\vartheta` where an article prints ϑ.
- **ρ / ϱ**: Perron's curly ϱ (PDF 10) is written `\rho`, the plain standard form.
- **lim sup with limit below**: `\limsup_{\mu=\infty}` in displays and the same inline.
  The print sets the limit below even in the text.
