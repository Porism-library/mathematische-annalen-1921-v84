# Notes: jung-1921

Jung, *Singuläre Punkte ebener algebraischer Kurven*, Math. Ann. 84, pp. 161–201
(PDF 167–207). File: `source/entries/jung-1921.ptx`.

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md) and
  the book's `transcription/conventions.md`; looked at finished entries (hilb-1921 and others)
  for the house style.
- Pass 1: OCR text of all 41 pages, then every page image. Manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against 300-dpi zooms of every page (three
  zooms a page), mathematics from the zooms, 600 dpi where a sub- or superscript was in doubt.
  Zooms are in `zoom/`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: 12 sections + introduction; displays (1)–(168) all present in order with
  `number="yes"`; 41 page comments, page 161 (PDF 167) to page 201 (PDF 207); 8 unlabelled
  italic statements as `theorem`; 2 footnotes; no figures.
- No macros added to `main.ptx`.

## Renumbered divisions

None. The twelve numbered sections are PreTeXt sections 1–12. The unnumbered "Einleitung" is
the chapter's `introduction`.

## Looks wrong in the original (kept as printed, with `<!-- As printed: ... -->`)

Each was confirmed on a zoom.

- PDF 169, § 1: "daß sich jede Funktion aus *R* auf eine und nur eine Art … zerlegen läßt".
  The sense needs "aus *T*" (R is a function there). The page prints R (zoom p169ausR).
- PDF 173, (8): `v = (c_1 l_1 + d_1 + c_1 μ).` has no factor λ. (6) and (7) give
  `… )λ`, as the first equation has (zoom p173e8b).
- PDF 181, § 6: "so oft auf- / aufnehmen". The line-end "auf-" is followed by "aufnehmen",
  so the word is doubled. It is kept as "aufaufnehmen".
- PDF 198, § 10: "die k-Spalte von h_{ϱ−k+1}". "k-te Spalte" is meant.
- PDF 205, § 12: "Nach (47), Nr. 7 wird … (P, Q)_0 = (𝔓, 𝔔)_0 − (sP, sQ)". The formula used is
  (45), Nr. 7. (47) is about σ. The xref goes to (47) as printed.
- PDF 206, § 12, statement (163): "definierte Primteiler zweiter *Stufe* 𝔅^(1)". The proof
  that follows calls 𝔅^(1) a Primteiler zweiter *Art*, and "zweiter Stufe" names the primes of
  the field P (Nr. 6). This may be the author's slip rather than the printer's.
- PDF 204, (149): `(𝔅_l, A/sA)` is printed with no comma between the two arguments.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 167: "nach" (Herrn Noether) has a damaged a (OCR "nsch").
- PDF 174, (12): the print is broken after g. Only a dot and the exponent p_1 show, so
  `g = λ^{p_1} μ^{q_1} E_1` has "= λ" supplied from the second equation `h = λ^{p_2} …`.
  Comment in the source.
- PDF 184: `π(𝔅_i) = 0` has a stray mark, like "(", before 𝔅_i.
- PDF 197, (110): the first subscript of `b_{kk}` is damaged.
- PDF 199, (124): a speck like a prime after the superscript of `b_{k-1,k}`, and a broken
  plus after it. Read as `+`, no prime.
- PDF 201: in the unnumbered display `A = λ'^a μ'^b 𝔄^{(ϱ-k)} = …`, the closing parenthesis
  of the last superscript `𝔄_σ^{(ϱ-k}` is not visible. Supplied.
- PDF 167, footnote 1: "Math. Ann. 9 und 23". The OCR reads 28. The zoom shows 23, and
  Noether's papers are in Math. Ann. 9 and 23.

## Judgments for the reviewer

1. **Eichfunktion B (PDF 170 ff.)** is printed in an upright, sans-serif-looking B, different
   from italic *B* (B(λ, μ) on PDF 178, B_i and B_P on PDF 194) and from Fraktur 𝔅. I wrote
   `\mathsf{B}`. This is a convention to add.
2. **≠** is printed in the old form, "=" with a vertical stroke, which looks like "+" at this
   resolution ("k + l", "f_1(0,0) + 0", "m_1 + 0"). I wrote `\neq` throughout, following
   scans.md. Where the sign is a real plus (in sums), it has a full horizontal bar of normal
   width.
3. **(10), (25), PDF 174/178**: the first coefficient in each bracket is Greek α (α_1, α_2, …,
   α_r; γ_1, …), and the second is Latin a, c (a_1 v_1, c_1 v_1). (25)'s derivation
   `(α_1 c_1 − γ_1 a_1)` is consistent with this. The shapes are distinct on the zooms.
4. **τ_κ, PDF 176**: "B_k(u, v; τ_κ)". The subscript of τ looks like Greek κ, unlike the Latin
   k of B_k beside it. I kept κ, with a comment. Elsewhere it is τ_k (PDF 186).
5. **(28), PDF 179**: `v_1 = e_1 u^{r_1} + e_2 u^{r_2} + ⋯`. The exponents are tiny and worn.
   I read them as r_1, r_2, but they could be γ-like letters. Please check at full resolution
   (zoom p179e28b).
6. **(131), PDF 199**: `A' = l_1' A_1' + l_2' A_2' + ⋯ + l_σ' A_σ'`. The A_i look primed on
   the zoom (p199e). Kept primed, with a comment.
7. **(12), PDF 174**: the condition below it reads "und wo p_1 p_2 > 0" (I read `p_1 p_2`).
   Then § 4 (PDF 175) uses "q_1 q_2 = 0 / q_1 q_2 > 0". Both are as printed.
8. **Einleitung**: PreTeXt's `introduction` takes no `title`, and neither `paragraphs` nor
   `title` is allowed inside it, so the heading "Einleitung" is not printed. It is recorded in
   a comment. A reviewer may prefer an unnumbered section if the book allows one.
9. **Statements as theorems**: eight italic statements with no heading are `theorem`s
   (standing rule). Shorter italic sentences inside a paragraph (definitions such as
   "Primkurve", "Quelle von 𝔅_1"; results stated in one sentence after "Wir haben also das
   Ergebnis" etc.) are `em`. The boundary was judged by whether the italic sets off a whole
   statement as its own paragraph. Borderline cases: PDF 177/179 "Es ist also die Zahl der
   Schnittpunkte …" (PDF 185, em), PDF 201 (em), PDF 206 "Wir können also …" (em).
10. **"Satzes", PDF 192**: "in Bestätigung des Satzes, daß zwei der Kurven 𝔅_i …". This is
    an xref with custom text to jung-1921-theorem-dritte-kurve (PDF 189).
11. **(73), (88), (97), (147), (162)**: brace-grouped displays are set with
    `\left\{ \begin{aligned} … \end{aligned} \right.`, and (60), (63) with `aligned`. Each is
    one numbered `md`, as printed with one number.
12. **Fraktur 𝔤_0(τ), PDF 207**: the second g_0 in (167) and after is Fraktur, unlike the
    italic g_0(τ_1) of (166). Written `\mathfrak{g}_0`.

## Conventions to add

- Eichfunktion (sans-serif B): `\mathsf{B}`.
- Old ≠ (= with a vertical stroke): `\neq`.
- Jung's further Fraktur letters: `\mathfrak{A}`, `\mathfrak{d}`, `\mathfrak{p}`,
  `\mathfrak{q}`, `\mathfrak{g}`.
- Curly rho: `\varrho`. Open epsilon: `\varepsilon`.
- Angle brackets for a linear system ⟨A⟩: `\langle A \rangle`.

## References to other entries

None. The two footnotes cite works outside the book (Noether, Math. Ann. 9 and 23,
Rend. Palermo 4; Roth, Monatshefte 27), with titles in `pubtitle`.
