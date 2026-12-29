# Notes: schauffler-1921, Über wiederholbare Funktionen

Printed pages 137–142, PDF 143–148. The whole article is transcribed, from its heading
(top of PDF 143) to the date line (PDF 148). The next article (poschl-1921) begins on a
new page (PDF 149).

## What was done

- Pass 1: read the OCR (`./scan pagetext 143 148`) and every page, wrote `manifest.md`.
- Pass 2: wrote `source/entries/schauffler-1921.ptx`. Prose was taken from the OCR and
  checked against 300-dpi zooms of every paragraph. All mathematics was read from zooms,
  with 400–600 dpi zooms where it was doubtful (the ≠ sign, eq. (4), the subscript on PDF 147, footnote 4).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure and markup decisions (please check)

- **Labels (V₁)–(V₅)** (upright V, subscript digit). (V₁) and (V₂) (PDF 143) are
  displays with a left-margin label, so they are `md` with `\tag{$\mathrm{V}_k$}`. (V₃) (PDF 143),
  (V₄) (PDF 144, inside the Lehrsatz) and (V₅) (PDF 148) are prose statements that begin
  with the label, so they are paragraphs with an `xml:id` that begin `<m>(\mathrm{V}_k)</m>`.
  kneser-1921 marks up its (𝔄) the same way. Every citation of a label is an `xref text="custom"`.
- **Lehrsatz** (PDF 144) is a `theorem` with no number in the original (run-in head
  "Lehrsatz."). PreTeXt adds its own heading ("Satz"). Inside the statement the
  labels (V₁)–(V₃) are printed again, each on its own line. They are kept as short
  paragraphs without ids, and references point to their first appearance on PDF 143.
  The words "des Lehrsatzes" on PDF 148 are `xref`s to it.
- The unheaded italic statement on PDF 148 ("Unter Beibehaltung der Voraussetzungen …",
  containing (V₅)) is a `theorem` under the standing rule. Its "Beweis." is a `proof`.
- The main proof's two parts, "I. (V₄) ist hinreichende Bedingung." (PDF 144) and
  "II. (V₄) ist notwendige Bedingung." (PDF 147), are kept as paragraphs inside the `proof`,
  with the italic words in `em`.
- **Equation numbers**: (1)–(26) are numbered `number="yes"`, since they run in order of first
  appearance ((4) comes first in the Lehrsatz, between (3) and (5)). The repeat of (4) on PDF 147
  is hand-tagged `\tag{4}` with no id. The Fraktur labels (𝔉), (𝔘), (𝔙), (𝔚), (𝔉ₙ) are hand tags
  (`\tag{$\mathfrak{F}$}` …). The repeat of (𝔉) on PDF 145 has no id.
- Spaced (gesperrt) words inside the italic theorem statements ("der *einen* Fixstelle",
  "nur die *eine* Fixstelle", PDF 144) and the italic "*ein* Glied" (PDF 146) are `em`.
- Multi-line centred displays (PDF 147) are `md` with `mrow`s and no alignment.

## Glyph readings

- The not-equal sign is printed as an equals sign with a vertical stroke (PDF 143, 145, 147).
  It is written `\neq` (scans.md). Look-alike checked at 433 dpi on PDF 143.
- ≦/≧ are written `\leqq`/`\geqq` (conventions). Each relation was read on a zoom.
- Summation and sequence index ν (v_ν, PDF 145–146) is written `\nu`. At text size
  ("i + 1 ≦ ν ≦ j", "ν = 1, 2, 3") it has the pointed bottom of Greek ν. The sequence
  letters u, v, w are Latin.
- α (PDF 147–148) beside a: the round open α is clearly distinct from the closed a in
  "a ≦ α ≦ b".
- ε is the curly ε (`\varepsilon`).
- In eq. (4) on PDF 144 the denominator is cut at the bottom of the fraction. It is read as η,
  as in the same formula on PDF 147.

## Faint or damaged marks (kept at their sensible reading, with a comment in the source)

- PDF 144, eq. (1): the x in "0 ≦ |x − c|" is broken, and only its lower half prints. Read as x.
- PDF 144, eq. (8): a speck above the "<" sign. Ignored.
- PDF 146, last line: the v of "v_r" is damaged. Read as v.
- PDF 147, first line: the last subscript in "u₀, u₁, …, u_q" is printed small and its descender
  hardly shows. Read as q.
- PDF 147: in "v₀ − v_r ≧ r·η" a speck sits between r and η. Read as rη, like "q η" in the line above.
- PDF 148, footnote 4: "Voraussetzungen" is heavily inked. The OCR read "Voraussetzungan", but
  the word on the page is "Voraussetzungen".

## What looks wrong in the original

Nothing confirmed. Two things a reader may stop at are kept as printed, with no comment
because they are not clear misprints:
- PDF 144: "daß δ nicht größer sei als die *größere* der beiden Zahlen c − a und b − c".
  This makes sense as printed (it keeps the set |x − c| ≧ δ from being empty).
- PDF 145: "Ist u₁ ≦ c − δ, so gilt die Ungleichung u₁ − u₀ ≧ η um so mehr" (follows from u₀ < u₁).

## Unreadable

Nothing.

## Cross-references outside the entry

Footnote 1 cites the author's earlier paper in `<pubtitle>Math. Ann.</pubtitle> 78 (1917)`.
Footnote 2 ("A. a. O., S. 53 unter „Satz II“") points into that paper, which is outside this
book. No XREF comment was written for it, since it is part of the citation.

## Renumbered divisions

None (the article has no divisions).

## Conventions to add

- The not-equal sign printed as "=" crossed by a vertical stroke → `\neq`.
- Condition labels like (V₁) → `(\mathrm{V}_1)`, in `\tag{$\mathrm{V}_1$}` on displays.

## Macros

None added.
