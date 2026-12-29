# Notes: perron-1921-2

Oskar Perron, *Lineare Differentialgleichungen unendlich hoher Ordnung mit ganzen rationalen
Koeffizienten*, printed pages 31–42, PDF 37–48.

## What was done

- Pass 1: read every page image (PDF 37–48) beside the OCR text; manifest in `manifest.md`.
  The entry fills PDF 37–48 entirely: it begins at the head of PDF 37, and PDF 48 ends with
  "(Eingegangen am 22. 3. 1921.)" followed by blank space. Hilb's 3. Mitteilung starts on PDF 49.
- Pass 2: `source/entries/perron-1921-2.ptx`. Prose from the OCR, checked line by line against
  300-dpi zooms; all mathematics read from zooms (300–600 dpi; 1000–1200 dpi for single marks).
  Page comments for printed pages 31–42. No macros added. No figures.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure

- § 1–§ 5 → `section`, numbered 1–5 by PreTeXt, as printed. No divisions renumbered.
- Statements A.–F. (PDF 37–38, upright type, bold letters) → an `ol marker="A."` inside a `p`
  (`perron-1921-2-saetze-a-f`), each `li` with an id; "vgl. S. 32 die Sätze D und F" (PDF 47)
  links to them. I did not use theorem blocks because PreTeXt would set them in italics and
  number them, while the page prints them upright and lettered. A reviewer may prefer six blocks.
- Satz 1, Satz 2 → `theorem` (PreTeXt numbers them 1, 2). Satz 1 includes the paragraph "Dabei bedeutet s …" and the
  auxiliary equation, all of which the page sets in italics (PDF 39). Satz 2 includes the italic paragraph
  "Das allgemeine Integral y hat dann die Form … Konstanten."
- Hilfssatz (§ 2, PDF 40) → `lemma`, no title, so PreTeXt numbers it 3. The page prints it as "Hilfssatz." with no number.
- Equations (1)–(32) are `number="yes"`, in order. Hand tags: (I), (II)+(III), (IV), (V), (VI), (21a).
- Display count per page (unnumbered + numbered), checked against the file: PDF 37: 1; 38: 3;
  39: 2; 40: 6; 41: 8; 42: 8; 43: 5; 44: 5; 45: 5; 46: 6; 47: 6; 48: 0.

## Judgments for the reviewer

1. **(II) and (III), PDF 40.** A single brace joins the two conditions to "ϑ < 1". I set them as one
   `mrow` with `\left.\begin{array}…\right\}` and `\tag*{(II), (III)}`, so the two labels
   sit side by side and are not stacked. Nothing in the article cites them separately.
2. **Footnote marks 8 and 9 inside displays (9) and (13), PDF 41–42.** The page sets the mark inside
   the display, after the parenthesised range and before the closing comma. A footnote cannot stand
   inside `md`, so each `fn` follows its display at once, with a comment.
3. **Two footnote marks on PDF 44, one footnote.** The marks are "(19)¹³)" and "Satz 2 bewiesen¹?)".
   The second mark's digits are smudged (13 or 12, zoomed at 1200 dpi). The page's only footnote, 13 ("Die Fälle n = 0 und p = 0
   erledigen sich wieder ohne weiteres."), is attached to the first mark, as the standing rule
   says, and the second mark is recorded in a comment. If the second mark is 12, it may be a
   deliberate repeat of footnote 12 (the proviso α₀ₚ ≠ 0, which holds for Satz 2 too). A
   reviewer may want to compare the scan.
4. **Y₁, …, Y_{n−p+s}, PDF 48.** The page prints capital italic Y here (zoomed at 1000 dpi: the
   glyph reaches cap height, like the "Y" of "Integrale Y" above it). The OCR gives "Y". Transcribed Y.
5. **Footnote 11, PDF 43.** "auch s = 0 ist. weil außerdem …": the mark after "ist" looks like a
   full stop, perhaps a comma with a broken tail. It is written as a comma, with a comment. The
   meaning is the same either way.
6. **"jeder" in Satz 2 (PDF 39)** is letter-spaced inside the italic statement → `<em>`
   (so PreTeXt prints it upright).
7. **(32), PDF 47.** The σ of the last numerator carries a speck like a diaeresis. I read it as σ, with a comment.
8. **Footnote 7, PDF 40.** A speck stands between "Satz" and "2" ("Satz˙2"). Ignored, with a comment.
9. **Statement (I), PDF 40, and α₀ₚ ≠ 0 (PDF 42, 43, 44, 47; h_p(σ) ≠ 0 on PDF 48).** The page has the old
   not-equal sign, which looks like a "+" with a stroke. It is written `\neq`, as hilb-1921-2 and perron-1921 do.
10. **"S. 39 rechts", "auf S. 39" (PDF 47)** link to the first line of the chain of equations on
    PDF 45 (`perron-1921-2-gleichungskette`). **"S. 32"** links to the paragraph holding the statements A–F.
11. **"Schlußbemerkung des § 1" (PDF 41)** links to § 1.
12. **(17), PDF 43.** The page prints "(λ = 0, 1, … p − 1)" with no comma before p − 1. Kept.
13. **Dotted rows** in the matrices of PDF 41, 43, 46 are written as `\cdots` (left matrices) and
    `\cdot` (identity matrices) in each column.

## What looks wrong in the original

Nothing found that is plainly a misprint. Items 3 and 5 above are print defects, not errors of the text.

## Cross-references to other entries

- Footnote 1 and footnote 4: "die zweite" / "zweiten Hilbschen Arbeit" → `xref` to `hilb-1921`.
- Footnote 6: "seine dritte Mitteilung" → `xref` to `hilb-1921-2`.
- Footnote 7: the title → `xref` to `perron-1921`. "Satz 2" →
  `perron-1921-theorem-summengleichung`. "§§ 1, 3, 4" and "§ 2" link to that entry's sections.
- Footnote 3 (Hilb's first paper, Math. Ann. 82 (1920)) and footnote 14 (Perron's Satz 2 in Math. Ann. 70)
  are outside the book. Each has an `XREF … not in this book` comment.

## Renumbered divisions

None.

## Conventions to add

- **ϱ / ρ**: Perron prints the curly rho ϱ (index ϱ in (26)–(30), PDF 46–47). Written `\varrho`,
  following the glyph, as hilb-1921 does and as the ϑ rule does for Perron.
- **κ**: the index in C_κ, x_{νκ}, D_{νκ} is κ (`\kappa`), not italic x.
- **Lettered upright statements** (Perron's A.–F.): `ol marker="A."` with an id on each `li`.
- **A footnote mark printed inside a display**: the `fn` follows the display at once.
