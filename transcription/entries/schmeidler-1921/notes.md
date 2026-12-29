# Notes: schmeidler-1921

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md) and the
  book's `transcription/conventions.md`.
- Pass 1: wrote `manifest.md` for PDF 309–326.
- Pass 2: transcribed the whole entry into `source/entries/schmeidler-1921.ptx`. The prose
  comes from the OCR (`./scan pagetext`), checked line by line against 300-dpi zooms of the
  page. All mathematics was read from zooms, at 450–600 dpi for the dense displays
  (PDF 313–314, 316, 320, 322–324). Each page has a page comment. Each numbered item has an
  `Original` comment.
- Display count checked page by page against the scan: every display on PDF 310–318 and
  320–325 is a `<md>`. PDF 309, 319 and 326 have none.
- Pass 3: `./scan validate` is clean ("validation: clean", "references: every one has its
  target").
- `source/main.ptx` was not changed: no new macros were needed.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| I. Abschnitt | 1 | schmeidler-1921-abschnitt-1 |
| II. Abschnitt | 2 | schmeidler-1921-abschnitt-2 |
| § 1 | 1.1 | schmeidler-1921-paragraph-1 |
| § 2 | 1.2 | schmeidler-1921-paragraph-2 |
| § 3 | 1.3 | schmeidler-1921-paragraph-3 |

The text's references "§ 1" (PDF 316) and "§ 3" (PDF 324) are `xref`s with custom text to
those subsections. The "Einleitung." heading cannot be printed, since `introduction` takes
no title (as in Jung and Kneser).

## References outside the book

Every "Satz I / III / V" (PDF 309, 310, 311, 312, 319) refers to the first Abhandlung
(Math. Ann. 81, pp. 223–234). Each carries `<!-- XREF: ... not in this book -->`.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

1. **PDF 314, (20), second line:** after the bracket the page prints h̄^r with a single bar.
   Lines 1 and 3 have h̿^r. The one bar sits at the height of the upper bar of a double bar,
   so it is probably h̿^r with the lower bar not printed.
2. **PDF 316, first two-line display, second line:** "≡ A h_t ∂G/∂z + A h_z ∂G/∂t" is printed
   with no minus sign. Differentiating (1) gives −A h_t ∂G/∂z, which also agrees with the
   next display.
3. **PDF 316, second display, second line:** "− A R k_t ∂G/∂z" is printed where the
   computation gives h_t.
4. **PDF 322:** "Dann gilt für κ ≦ r − 1" (≦ confirmed at 600 dpi). The corresponding
   condition on PDF 313 is κ ≧ r − 1.
5. **PDF 322, (18)', fourth line:** after (C'''_* − v_1 B'''_*) the page prints h̄^{r−1} with
   one bar. Same situation as item 1.
6. **PDF 324, the determinant multiplied by R:** the middle row is printed "h_v h_v h''_v";
   the second entry should be h'_v.

Noted but not marked as misprints:
- PDF 314: "Analoge Gleichungen ergeben sich für G_1(h_1, k_1) usw." is printed clearly; by
  analogy one might expect G_1(f_1, g_1).
- PDF 319: "von der unendlich fernen Geraden in n getrennten ... Punkten": the page prints
  n, where the context (a form of degree r+1) might suggest r+1.
- PDF 323: "differentiieren wir (1)" has no prime although (1)' is meant. The `xref` points
  to (1)' and shows the printed "(1)".
- PDF 316: "Differentation" (sic) is the page's spelling; kept.

## Worn or broken marks (read at the sensible reading, with a comment)

- PDF 310: the paper is damaged at the right edge, so the end of "vorbehalten." is lost.
- PDF 314: the bar over g in "h̄ ḡ(h_1, k_1)" is faint.
- PDF 316: in (24) the numerator after B'_1 looks like δG_1; read as ∂G_1. In
  "b''_0 = c'_0 = 0" the 0 is broken.
- PDF 317: the sign in (26) is worn (two bars clear, a third faint); read as ≡.
- PDF 322: in (12)' the first comma of h(u_1, ...) looks like a semicolon.
- PDF 326: the k of "Charakteristikum" is broken.
- PDF 314, (20), and PDF 323, (20)': small superscript figures read as 2 (z_1^2, u_1^2, and
  the moduli κ−r+2). The type's small 2 and 3 are close; these 2s have the same shape as the
  2 in r² on the same line, and agree with the z_1^2 of (17).
- PDF 320: the exponents of x^5y^3 and x^6y^2 are small and worn. They are read so because
  the sentence says these are products of dimension 8.

## Judgments for the reviewer

- **Greek Α, Β (PDF 310, 315, 316, 320, 323).** In displays (1)–(3) the coefficients on the
  right (beside Γ) are slanted and look exactly like the Latin A, B on the left (600-dpi
  zoom, PDF 310). The text on PDF 315 sets them upright beside the italic Latin letters
  ("B, C, Β und Γ"; "A, B′, B″, Γ′, Γ″"), and (1)' on PDF 320 has upright Α, Β, Γ, Δ. All
  are written `\mathrm{A}`, `\mathrm{B}`. On PDF 323 "Konstanten von A, …, Δ'''" the A is
  printed italic like a Latin A, but it is written `\mathrm{A}` because it stands for the
  Greek series.
- **κ (kappa):** the glyph is the curly ϰ; written `\kappa`. **ϱ (rho):** the glyph is the
  curly ϱ; written `\rho`. Both follow the "plain, standard rendering" rule.
- **Not-equal:** the old =|= sign (it looks like "+" at 150 dpi) is written `\neq`
  (PDF 312, 313, 317, 325).
- **Shared moduli across several numbered lines.** (15)–(17) (PDF 313) and (15)'–(17)'
  (PDF 322) are printed with a right brace before (𝔑₁) and another before (𝔐₁).
  (21)–(22) (PDF 314) and (21)'–(22)' (PDF 323) are printed with the modulus once, between
  the lines. Each printed label needs its own number or tag, so the modulus is repeated on
  each line instead. A comment at each place records the original layout.
- **Theorem-like blocks.** The italic, unheaded statement on PDF 313 ("Für die so
  bestimmten Polynome … behaupten wir nun …") is a `claim`. The Hauptsatz (PDF 318) and its
  generalisation (PDF 325–326) are `theorem`s, without titles. Several other italic
  sentences stay `<em>` inside their paragraphs, because they are part of a sentence or are
  short remarks rather than statements set apart:
  - PDF 314, "beweisen wir für κ ≧ r − 1 …";
  - PDF 315 and 323, "Unsere/Diese Annahmen sind … erfüllt …";
  - PDF 316, "Wir können nun aber auch leicht zeigen …";
  - PDF 317, "und behaupten nun die Isomorphie …";
  - PDF 319, "Zugleich zeigt sich …";
  - PDF 325, "Dann wollen wir zeigen …".

  A reviewer may prefer some of these as `claim`s.
- **Letter-spacing inside italics:** "linear" (PDF 310) and "invariant" (PDF 318) are spaced
  within italic sentences. Recorded in comments; "invariant" in the Hauptsatz is `<em>`
  (it prints upright inside the italic statement).
- The PDF 309 footnote cites "23, S. 311–380". The "380" was confirmed at 600 dpi.

## Conventions to add

- Greek capitals Alpha and Beta used as coefficient names beside Γ, Δ: `\mathrm{A}`,
  `\mathrm{B}`.
- ϰ → `\kappa`; ϱ → `\rho`.
- The old not-equal sign =|= → `\neq`.
- Double overbar → `\bar{\bar{h}}`.
- A modulus shared by several numbered lines through a brace is repeated on each line
  (each line keeps its own number).

## Not done here

HTML/PDF builds and the comparison are the worker's and the reviewer's (per the job). The
wide displays (18)', (20)' (PDF 322–323) and the determinant display (PDF 324) should be
checked in the PDF build for overfull lines.
