# Notes: bonnesen-1921

T. Bonnesen, "Über eine Verschärfung der isoperimetrischen Ungleichheit des Kreises …",
printed pp. 216–227, PDF 222–233. The article has the pages to itself: it starts at the top
of PDF 222 and ends at the foot of PDF 233.

## What was done

- Pass 1: I read every page image next to `./scan pagetext 222 233` and wrote
  `manifest.md`.
- Pass 2: I wrote `source/entries/bonnesen-1921.ptx`. The prose comes from the OCR, checked
  against the page images. All the mathematics comes from zooms (300 dpi, and 450–600 dpi
  for the labels of the figure argument on PDF 226–227). There are page comments for
  printed pp. 216–227.
- Four figures were cropped (`assets/bonnesen-1921-figure-1` … `-4`). Each crop was checked
  against a 150-dpi zoom of the same box, and each figure has an empty caption (the page
  prints only "Fig. N.") and a description.
- Pass 3: `./scan validate` is clean and every reference has its target.
- Displays counted page by page against the scan (PDF 222: 3, 223: 5, 224: 2, 225: 5,
  226: 0, 227: 4, 228: 3, 229: 2, 230: 8, 231: 4, 232: 7, 233: 3). The file has the same
  counts.
- No macros added. `\operatorname{tg}` is written inline.

## Structure

- The untitled opening is an `introduction`. The parts I., II., III. are `section`s, and
  the articles 1.–8. are `subsection`s with empty titles, each with an `Original` comment.
- Satz 1–3 are `theorem`s. The closing italic statement "Unter allen konvexen Körpern …"
  (PDF 233) has no heading, but under the standing rule it is a `theorem` too, so PreTeXt
  will give it a heading and a number the page does not print.
- The place and date ("Kopenhagen, den 10. Mai 1921.") and "(Eingegangen am 12. 5. 1921.)"
  are plain paragraphs, as in the other entries.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. | section 1 | `bonnesen-1921-section-ebene` |
| II. | section 2 | `bonnesen-1921-section-kugel` |
| III. | section 3 | `bonnesen-1921-section-raum` |
| 1.–6. | subsections 1.1–1.6 | `bonnesen-1921-article-1` … `-6` |
| 7. | subsection 2.1 | `bonnesen-1921-article-7` |
| 8. | subsection 3.1 | `bonnesen-1921-article-8` |

The articles are numbered straight through the parts in print. Neither the article nor any
other entry refers to a part or an article by its number.

## Equation numbers

The printed run is (1)–(20), but **(16) is printed twice**: once for the sphere of radius a
(PDF 231) and again for Cauchy's surface integral (PDF 232). The first (16) and all the
others use `number="yes"`. The second is hand-tagged `\tag{16}`
(`bonnesen-1921-equation-16-cauchy`), so (17)–(20) keep their printed numbers. Nothing
refers to either (16).

## What looks wrong in the original (kept as printed)

- PDF 231–232: equation number (16) used twice (see above). There is a comment at both
  places.
- PDF 232: "dessen Flächeninhalt (ϱ) durch die Formel": the f of f(ϱ) is missing. The zoom
  shows a bare "(ϱ)". It is kept, with an `As printed` comment.
- Notation, not a misprint: in § 2–3 (PDF 223, 225) the inner circle is C and the outer
  circle c. From § 5 on (PDF 228, 230, 232) the outer circle is C and the inner c. Kept.
- PDF 222 vs 227: the opening gives the sharpened inequality as (π/4)(R − r)², while (7)
  writes π((R − r)/2)². The two are equal, and both are kept as printed.

## Judgments a reviewer should check

1. **PDF 231, "Kugelfläche vom Radius l"**: at 600 dpi (zoom `p231g`) the glyph is a
   slanted italic letter l with a curled foot. It does not look like the upright digit 1 of
   "Kugelradius gleich 1" (PDF 229). The sense (a unit sphere, later called the
   "Einheitskugel") suggests 1. I transcribed `l` as the shape shows. This changes the
   reading, so a person should decide.
2. **PDF 231, Bernstein's inequality, sin² (R − r)/(4(1 + 2π))**: the π in the denominator
   is a small, blurred glyph (zoom `p231e`; the OCR reads "x"). I read it as π, matching
   2(1 + 2π)² in the next display, where the same glyph appears.
3. **PDF 226, "die Geraden A₁P₁, A₂P₂′P₂, …"**: the subscripts are tiny. The figure's own
   labels (P₂, P₂′ near A₂; P₃, D₃ near A₃; zooms `fig3left`, `fig3right`) back A₂P₂′P₂,
   the sector angles A₂, A₃, and the line A₃P₃.
4. **PDF 227, "D₃D₄ sondern A₃D₃ … Doppelsektor A₃ … Trapez A₃M₃M₄P₄ … A₄D₄D₃P₄"**: read at
   300–600 dpi and consistent with the labels of Fig. 4.
5. **PDF 232 footnote 2, "Comptes rendus 13 (1841)"**: the OCR reads 18, but the zoom shows
   13 (volume 13 is the 1841 volume).
6. Footnote 1 (PDF 222): "Köbenhavn" with ö, as printed.

## Faint or broken marks (kept at their sensible reading, with comments)

- PDF 224: a speck over the first φ of φ = rp − f − πr².
- PDF 225: a broken plus in r(a₁ + c₁ − k₁) ≧ 2t₁. A broken m in "Wert von m".
- PDF 228: a broken second equals sign in (9), f = πRr.
- PDF 229: a broken "welche" and a broken first equals sign in p = π(R + r).
- PDF 230: a broken M in the denominator 2(2π)²/M.

## Conventions to add

- Roman part numbers I., II., III. with articles numbered straight through as subsections
  with empty titles (see Renumbered divisions).
- "tg" is written `\operatorname{tg}`.
- A figure whose caption prints only its label ("Fig. 1.") gets an empty `<caption/>`.

## Glyph choices

ϱ is `\varrho` (the open rho throughout). φ is `\varphi`, following the conventions. ≧ ≦
are `\geqq \leqq`, and the strict signs `>` and `\lt` were each read on a zoom. In
particular, Satz 1 and Satz 2, (4) and (5), and (6) print the strict >, while (7), (8),
(14), (15), (16), (19) and (20) print ≧.
