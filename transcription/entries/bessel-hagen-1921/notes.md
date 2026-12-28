# Notes: bessel-hagen-1921

Erich Bessel-Hagen, "Über die Erhaltungssätze der Elektrodynamik", printed pages 258–276,
PDF 264–282. Written to `source/entries/bessel-hagen-1921.ptx`; no macros added to
`main.ptx`; no figures.

## What was done

- Pass 1: read the OCR text of PDF 264–282, looked at every page image, and wrote `manifest.md`.
- Pass 2: took the prose from the OCR and checked it against zooms. Read every formula from
  zooms at 300–600 dpi (the `zoom/` folder). I placed the zoom boxes from `./scan lines`
  positions (points × 2.083 = pixels), because the page images as shown to me are scaled.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan. They agree: 1, 1, 4, 4, 4, 3, 4, 3, (table),
  2, 4, 4, 4, 6, 4, 2, 4, 1 for PDF 264–282.
- Equations (1)–(28) are `number="yes"` in printed order, so the build shows the printed numbers.
  (27 b_z) and the second (27) (c, d_r, d_z) are hand-tagged.

## Looks wrong in the original (kept as printed, with `<!-- As printed -->` comments)

1. **PDF 264**: the display x² + y² + z² − c⁴t² = 0. The exponent of c is a 4 at 600 dpi,
   clearly unlike the 2s beside it. c² is meant (c² dt² on PDF 265). Transcribed `c^4`.
   **Please check**: it changes the formula.
2. **PDF 266**: "Erweitungen" (for "Erweiterungen"). Confirmed on the zoom.
3. **PDF 269, (10)**: the last term has `(-1)^r` while the derivative order is σ (σ in (9) and
   in the same term). At 600 dpi the exponent looks like r, not σ. Transcribed `r`.
4. **PDF 282, (27 d_z)**: the integrand is `𝔯 W_e/c²` with no exponent on 𝔯. The scalar
   equation and (25 d_z) need 𝔯². Transcribed as printed.

## Unreadable / supplied

- **PDF 278, (23 a)**: in Σ_i ∂/∂x_i S_λi the denominator shows only the subscript i (∂x not
  printed). "∂x_i" is supplied from b)–d), with an `UNREADABLE` comment.

## Faint marks read at their sensible value (not questions)

- PDF 268: the second ε in B_i = ε₁B_i⁽¹⁾ + … + ε_ϱB_i⁽ϱ⁾ has a speck like an accent → plain ε_ϱ.
- PDF 268, (8) and footnote 14: the small subscripts read as i (B_i, x_i, α_i, β_i). The dot of
  the i is lost, but the context (B_i) fixes it.
- PDF 272: "El‹ktromagnetischer" has a broken e → "Elektromagnetischer".
- PDF 275: "kon tragredient" is broken → "kontragredient". In "dx_i dx_k" the second subscript is
  faint → k.
- PDF 280, (25 d_r): the "+" after 𝔯(𝔯𝔤) has a speck before it → "+".
- PDF 280, (25 d_z): a stray mark after c²t² inside the parenthesis → ignored.

## Judgments a reviewer should check

- **Second Noether theorem (PDF 269)**: it is set in italics, but as a daß-clause inside the
  sentence "… und besagt, daß …". I kept it as `<em>` inside the paragraph, not as a
  `theorem`, because a block would break the sentence. The first theorem (PDF 267, a full
  sentence after a colon) and the two italic statements on PDF 282 are `theorem` blocks.
- **Footnote 18** is printed on the table heading "Tabelle der Bezeichnungen". PreTeXt allows no
  `fn` in a title or a cell, and `tn` would re-letter it, so it hangs on the last word before
  the table ("Lichtgeschwindigkeit."), with a comment.
- **Table (PDF 272–274)** is one `table` with a `tabular` of two columns. The column heads are
  printed again on each page, once here. Formulas set on lines of their own in the cells are
  `line`s with `m`, since a cell holds no `md`. The rules follow the print: double top rule
  (`major`), a rule under the heads, and a vertical rule between the columns.
- **Fraktur p**: v. Laue's stress tensor is read as Fraktur 𝔭 (`\mathfrak{p}`), from the
  pointed tick at the top left of the bold "p" (PDF 273, 274, 280). The same goes for 𝔤, 𝔮, 𝔯
  (all Fraktur, as in v. Laue).
- **κ** (gravitational constant, PDF 270–271) is printed in the ×-like old kappa → `\kappa`.
- **α_k vs a_k** in (11 b) and (17 a): read as α (round, open bowl, per the conventions).
- **"≠"** in (8), in the table (δ_ik) and in the ψ_ik sum (PDF 271) is printed as the old sign
  that looks like "+" → `\neq` (scans.md).
- **Variational integrals** (PDF 269, 271, 275): the bars above and below the integral sign(s)
  are written `\overline{\underline{\int}}` (and `\iiiint`).
- **Δiv** (14) is written `\mathop{\Delta iv}`, Rot (15) `\mathop{\mathfrak{Rot}}`. The Fraktur
  "div" of (25), on PDF 279 and in footnote 23, is `\mathop{\mathfrak{div}}`; roman div is
  `\operatorname{div}`.
- **References with sub-labels** ("27 a_r, a_z und b_r", "(12a)", "(25a_r)", "(17d)", "14 II",
  "II.") are `xref`s to the numbered display or row, with the printed text (`text="custom"`).
  "a_z) und b_r)" after an xref stay plain text.
- **"auf Seite 266 — 268"** (PDF 278) is an `xref` to the table, with the text "266–268".
- **Footnotes whose formulas are printed as displays** (14, 20, 23) hold the formulas inline,
  each with a comment. Footnote 20's formula is very long.
- **Footnote marks inside displays** (12 in (7), 15 after (10), 22 and 23 in (25)): each `fn` is
  placed right after its display, with a comment saying where the mark is printed.

## Renumbered divisions

None. §§ 1–7 are sections 1–7.

## Conventions to add

- Fraktur letters for v. Laue's vector notation (𝔯, 𝔤, 𝔭, 𝔖, 𝔈, ℌ, 𝔮, 𝔉, 𝔊, 𝔏, ℭ) →
  `\mathfrak{…}`. Fraktur operator words → `\mathop{\mathfrak{div}}`, `\mathop{\mathfrak{Rot}}`.
- ϱ is printed as the open-tailed rho → `\varrho`. ε as the round epsilon → `\varepsilon`.
- The old "not equal" sign (=|=, looks like +) → `\neq`.

## Cross-references to other entries

None.
