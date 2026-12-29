# Notes: poschl-1921

Theodor Pöschl, *Ebene Bipotentiale, die nur von einer Veränderlichen abhängen*,
printed pages 143–148, PDF 149–154. Transcribed whole, from the heading on PDF 149 to the end
of the "Zusatz bei der Korrektur" on PDF 154 (the article has its pages to itself).

## What was done

- Pass 1: read the OCR (`./scan pagetext 149 154`) and every page image; manifest in
  `manifest.md`.
- Pass 2: prose from the OCR checked line by line against zooms; all mathematics read from
  zooms (300 dpi, 600 dpi for signs, exponents and bars). Written to
  `source/entries/poschl-1921.ptx`. Two macros added to `source/main.ptx`:
  `\poschlSin` (𝔖in) and `\poschlCof` (𝔈of), the Fraktur hyperbolic functions.
- Pass 3: `./scan validate`: clean, every reference has its target.

Structure: four sections (printed 1–4, PreTeXt numbers 1–4 match). Cases I, II, III of § 3
are `paragraphs` titled with the numeral (ids `poschl-1921-case-I`, `-II`, `-III`), so that
"Fall I", "Fall II" in § 4 are xrefs. Cases a), b), c) of § 4 are words of their paragraphs.
Equations (1)–(32) are numbered by PreTeXt (`number="yes"`); (32′) has `\tag{32'}`.
Eleven unnumbered displays, plus the line of three formulas in § 4 c).
Display counts per page checked against the file: PDF 150: 8 numbered + 1;
151: 7 + 4; 152: 6 + 5; 153: 8 + 0; 154: 4 numbered (30, 31, 32, 32′) + 3.
Footnotes 1 and 2 (PDF 149). The date line and the Zusatz follow the house form of the
other entries (plain paragraphs, comments saying the Zusatz is in small type with a spaced
run-in head).

## Looks wrong in the original (kept as printed)

- PDF 154, § 4 b): "p = q + 0". At 600 dpi the middle sign is a plain plus, the same as the
  other plus signs on the line. The sense (Fall II, a double root that is not zero) calls
  for "p = q ≠ 0". Kept, with an `As printed` comment.

## Judgments for the reviewer

1. PDF 149, title: the mark after "Bipotentiale" prints like a period. I read it as a comma
   with a worn tail (the survey and the sense agree) and added a comment.
2. PDF 151, operators "2∂/∂ζ und 2∂/∂ζ̄" (twice: before (11) and before (13)). The second
   ζ's bar cannot be told from the fraction rule. I read it as ζ̄, since there are two different
   operators and (11) has ∂P̄/∂ζ̄ with a visible bar. In the second pair the fraction rules
   are also worn.
3. PDF 154, (30) and (31): the exponent variables are too small to tell ζ from ξ by
   shape. I read (30) as pζ, p̄ζ (ω has "the form (22)") and (31) as 2pξ, 2p̄ξ
   ("(24) bleibt in Geltung"), with comments. **Please check these on the scan.**
4. Worn fraction rules, written as fractions: (6) X′/X = −φ (PDF 150); φ″/φ′ = 2φ − a (PDF 151);
   the 1/p in (27) (PDF 153). Faint marks with no effect on the meaning.
5. PDF 152, (18): the minus before "aw" has a slightly wavy stroke. It is a minus, which the
   algebra of the line before also requires.
6. PDF 150, (2): the relation sign after the first λ has three bars, so ≡ (`\equiv`).
   The closing modulus bar of |f′(ζ)|² is faint.
7. PDF 152: "log 1/|ω²|" is printed with the bars around ω², kept so.
8. The italic capital Δ of the Laplacian is written `\Delta`, Δ* is `\Delta^*`, and the Fraktur
   ℜ (real part, PDF 152) is `\mathfrak{R}`.
9. PDF 154: in "A₁ = A₁* + iB₁*," the final mark is tiny; I read it as a comma
   (mid-sentence, before "und").
10. The bold-italic words *Bipotential*, *eigentlich*, *eigentliche* (PDF 149) are `<em>`.

## Unreadable

Nothing.

## Renumbered divisions

None. The sections keep their printed numbers 1–4. The cases I–III keep their numerals as
titles.

## Conventions to add

- Fraktur hyperbolic functions (𝔖in, 𝔈of, presumably 𝔗g elsewhere): written with
  `\mathop{\mathfrak{S}\mathrm{in}}` and the like, here as entry macros `\poschlSin`,
  `\poschlCof`. The book might want shared macros for these.
- `\equiv` for the three-barred sign of definition (PDF 150).
