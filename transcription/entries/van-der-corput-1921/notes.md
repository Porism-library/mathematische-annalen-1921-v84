# Notes: van-der-corput-1921

## What was done

- Read job.yml, the skill's SKILL.md, scans.md, pitfalls.md, identifiers/numbering/macros/block-classes references, and transcription/conventions.md, and looked at hilb-1921-2, siegel-1921, neder-1921 and bonnesen-1921 for house style.
- Pass 1: manifest.md.
- Pass 2: transcribed PDF 59–85 (printed 53–79) into `source/entries/van-der-corput-1921.ptx`: prose from `./scan pagetext` checked against 300-dpi zooms, mathematics from zooms (600–1200 dpi where dense). Page comments for every printed page.
- Figures: `./scan crop` made `assets/van-der-corput-1921-figure-1/2/3` (PDF 83, 83, 85), each placed in a `figure` with an empty caption (the page prints only "Fig. N.") and a `description`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- I counted displays page by page while writing. Other shell commands (grep) were refused, so the counts are mine, not a script's. Numbered displays (1)–(53) have `number="yes"`, in order; (55)–(69) have `\tag{N}`.

## Structure decisions (please check)

- **Einleitung / Hauptteil** are unnumbered headings in the original. They are `section`s, and PreTeXt will number them 1 and 2 (see Renumbered divisions).
- **Voraussetzung A and B** (PDF 60, 61) are printed as the margin labels "A." and "B." beside a brace. I made each a one-item narrow `dl` titled A or B, so that they take no number from the theorem counter. The text refers to them as "Voraussetzung A" and so on, which are `xref text="custom"`.
- **Satz/Hilfssatz numbering.** Satz 1–6 are `theorem`s, Hilfssatz 1–3 are `lemma`s, and "Erste/Zweite/Dritte Anwendung" and the "Anwendung" after Satz 6 are `corollary`s titled with the run-in name. PreTeXt puts them all on one counter, so the printed numbers are not reproduced (as in siegel-1921). The printed label is in each `Original` comment, and every reference to "Satz 6" and the like keeps the printed words as `xref text="custom"`.
- The "Anwendung" after Satz 1 (PDF 65–68) and the two "Bemerkung"s (PDF 72, 73) are prose with no italic statement, so they are titled `paragraphs`.
- **Equation (54) is never printed.** The run goes (53) on PDF 77 to (55) on PDF 78. So (55)–(69) are hand-tagged, as the standing rule requires.
- In footnote 3 (PDF 60) and footnote 10 (PDF 65), a formula is displayed inside the note. PreTeXt allows no `md` in `fn`, so these are inline `m` with a comment (as in polya-1921).
- Footnote mark 13) stands inside display (60) after O(y) (PDF 82). The `fn` is placed right after the display.

## Readings a reviewer should check

- PDF 59, (2) and (3): the exponent 1/8 in (2) and the exponents 3/2 and 1/2 in (3) are too small to read by shape. I read them from the same quantities printed larger on PDF 67 (the factor e^{−2πib²−πi/8} and display (27)). A comment marks this in the file.
- PDF 72, (38), (40) and the bound for |b_m|: in this type the digits 3 and 8 cannot be told apart by shape at the scan's resolution. I read them as 3: 3√3 and ∫₃ (the m = 3 term), 5/3 in (40), and t/3 (because 1/π < 1/3). Comments mark each.
- PDF 85: the small exponents under the cube root and in O(u^{1/2}v^{1/2}) are read to agree with the definition of ϱ just above. A comment marks this.
- PDF 67: the q in √(q/2), the argument of ḡ, is worn to a trace. I read it as q (a faint mark that does not change the meaning).

## Looks wrong in the original (kept as printed, each with an `As printed` comment)

- PDF 69: "Da Summe (29) zerlegbar ist": "Da die Summe" is probably meant.
- PDF 71, last display: Σ √|m| / |a_m|, with the fraction inverted. |a_m|/√|m|, as in (35), is meant.
- PDF 71, first display: the second sum has a_m without absolute-value bars. I noted it in a comment only (it may be intended), not as a misprint.
- PDF 78, the second statement of the Dritte Anwendung: the exponent is printed 2πi f(n) − ψ(f(n)), with neither μ nor the bracket. 2πi(μ f(n) − ψ(f(n))) is probably meant.
- PDF 79, Hilfssatz 3 proof: in both g(n ± 1/2) formulas the bracket opened in the first line is never closed. The brackets are transcribed as printed.
- PDF 84: U_τ = 2^{−τ} x^{1/(f+2h)}. The zoom clearly shows f+2h, but the abscissa of P_τ (PDF 83) has x^{1/(f+h)}, so 1/(f+h) is probably meant.
- PDF 65, footnote 10: "Klasse 71" for the 1912 Wiener Sitzungsberichte, whose volume is numbered 121. Kept as printed, with a comment; it is not raised as a correction.

## Faint marks (no question for a person)

- PDF 59, fn 2: the lower bar of the first ≦ is faint.
- PDF 62: the a of "falls" is broken.
- PDF 63, fn 7: a white flaw covers the d of "der".
- PDF 71: a white flaw covers the end of "beweisen".
- PDF 78: a white flaw covers part of "ist als". The multiplication sign in |μ|·|f′(β) − f′(α)| is printed as a period on the line.
- PDF 80: the r of "Bereich" is damaged.
- PDF 85: the e of "der" is broken.

## Unreadable

- PDF 61, display (10): the coefficient before |f′(β) − f′(α)| in the numerator is a tiny stacked fraction, a digit over a digit. The scan does not resolve it even at 1200 dpi, and the mathematics does not force one value: Satz 3 with a_m = 1/(2π²m²) (PDF 72) gives about 1.42 for this term, so any printed constant above that would fit. It is written `\frac{?}{?}` with an `UNREADABLE` comment. A better scan or another copy of the volume is needed.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| Einleitung (unnumbered) | 1 | van-der-corput-1921-einleitung |
| Hauptteil (unnumbered) | 2 | van-der-corput-1921-hauptteil |

## Conventions to add

- ρ in this article is the curly ϱ throughout: write `\varrho`.
- The Fraktur 𝔑 of the real part (PDF 63, 82): write `\Re`.
- Assumptions printed as margin letters beside a brace (Voraussetzung A, B): a one-item narrow `dl` titled with the letter, cited with `xref text="custom"`.
- The primed sum Σ′: write `{\sum_{...}}'`.
- "cotg" is written `\operatorname{cotg}`; Min, Max as `\operatorname{Min}`, `\operatorname{Max}`; "Lim" with the limit beneath as `\operatorname*{Lim}_{...}`.
