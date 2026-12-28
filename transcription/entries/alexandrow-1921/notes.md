# Notes: alexandrow-1921

## What was done

- Pass 1: read PDF 258–263 (printed 252–257) from OCR text and page images; manifest written.
- Pass 2: transcribed the whole article into `source/entries/alexandrow-1921.ptx`. Prose from
  the OCR text checked against zooms; every display read from 300–600 dpi zooms.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count matches the page on every page (258: 2, 259: 7, 260: 6, 261: 4, 262: 3, 263: 2).
  The two formulas set on lines of their own in footnote 6 (PDF 261), and the one in footnote 2
  (PDF 258), are inline `<m>` because a PreTeXt `fn` cannot hold a display (comments in the source).

## Judgments for the reviewer

- **Lemma** (PDF 258–259): the original sets the statement in italics without a heading;
  marked up as `lemma` per the standing rule, so PreTeXt adds a heading. Its proof has no
  "Beweis." heading and is left as plain paragraphs (not `proof`).
- **Zusatz** (PDF 260): marked up as `corollary` (PreTeXt will print "Korollar" with a number;
  the original prints "Zusatz." with no number). The references "Zusatz § 1" and "den Zusatz
  des § 1" (PDF 263) are `xref`s to it and to section 1.
- **Footnote marks inside displays**: marks 2 (PDF 258, after "→ J") and 3 (PDF 259, end of
  the O-conditions) are printed inside the display; the `fn` is placed right after the `md`.
- **ϱ vs ρ** (PDF 259): "(ϱ > 0)" zoomed at 600 dpi shows the curly open rho; written
  `\varrho` everywhere (also in the small exponents on PDF 259–260, where the glyph is too
  small to tell from "e"; context makes it the same ϱ).
- **ν vs v**: the integration variable has the pointed bottom of Greek ν (PDF 258, 259); `\nu`.
- **ε_ν** (PDF 260): written `\varepsilon` (the open epsilon of the typeface).
- **∞ in limits**: the small ∞ in the limits of integrals is blurred and looks like "x"/"z"
  on every page (e.g. lower limit of ∫|f(α)|dα, PDF 261; PDF 263). Read as ∞ (+∞ / −∞
  where a sign is printed). A faint mark; not a question.
- **Date line** (PDF 263): OCR has "23. 3. 1921"; the 600-dpi zoom shows "28. 3. 1921".
  Transcribed 28; reviewer may confirm.
- **First display of the lemma's second paragraph** (PDF 259): "ψ(0) = 1, und mit t → ∞:" and
  the three O-conditions are one `md` with two `mrow`s.
- **"l. c."** (PDF 261, 262) kept as words, not linked (it means Fejér's paper, footnote 1).
- **"Dini, Grundlagen"** (footnote 4, PDF 259): "Grundlagen" put in `pubtitle` as a book title.

## Looks wrong in the original (kept as printed)

- PDF 263, last display: `e^{-νy} d y` — the differential is printed "d y"; dν is meant.
  Comment `<!-- As printed -->` in the source.
- PDF 261 (and PDF 263): `e^{-ν²t}` with ψ(t) = e^{-t²}, where ψ(νt) = e^{-ν²t²}; the article
  is consistent with itself (r^{ν²} with r = e^{-t}, and the heat-equation formula), so this may
  be the author's intent. Comment in the source at PDF 261. Not a correction candidate without
  a second reviewer.

## Renumbered divisions

None (§ 1, § 2 → sections 1, 2).

## Conventions to add

- `\varrho` for the curly rho (Alexandrow, PDF 259).
- Footnote displays: a formula set on its own line inside a footnote becomes inline `<m>` with
  a comment (PreTeXt `fn` holds no display).

## Unreadable

Nothing.
