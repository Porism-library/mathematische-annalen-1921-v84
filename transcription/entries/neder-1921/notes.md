# Notes: neder-1921 (L. Neder, Zur Theorie der trigonometrischen Reihen)

Printed pages 117–136, PDF 123–142. The file is `source/entries/neder-1921.ptx`, and one macro was added to `source/main.ptx` (`\nedercossin`).

## What was done

- **Pass 1.** Read every page image beside the Tesseract text. For the worn spots, the library text was also read for PDF 123–126. The manifest is in `manifest.md`.
- **Pass 2.** Transcribed the whole entry: the prose from the OCR, checked line by line on 300-dpi zooms, and every formula from the zooms (600 dpi where dense). There is a page comment at each printed page, and an `Original` comment on every numbered block, display, footnote and division.
- **Pass 3.** `./scan validate` is clean, and every reference has its target.

## Structure decisions

- The opening paragraph is the chapter's `introduction`. Each Abschnitt is a `section`, and each § is an untitled `subsection` (`<title/>`).
- **Theorems.** Hilfssatz 1–4 are `lemma`. Hauptsatz, Riemanns Lokalisationssatz, Satz von Hobson and "Ein Satz über die gleichmäßige Konvergenz der Potenzreihen auf dem Rande des Konvergenzkreises" are `theorem` with the printed name as title. Satz I and II are `theorem` with titles "I" and "II".
- **Italic statements without a heading** are `theorem` without a title:
  - Plancherel's theorem (PDF 137);
  - the § 4 statement (PDF 139);
  - the § 5 statement (PDF 141), which is phrased as a noun clause, "Nachweis, daß ...". Reviewer: check that this one should be a theorem.
- **Numbering.** All theorem-like blocks share PreTeXt's one counter, so the built numbers differ from the printed ones. Every printed label is kept in a title or an `Original` comment.
- **Equation labels.** The equation numbering restarts in each Abschnitt, so every label is a hand `\tag`. That includes (37) and (38), Riesz's own numbers in the quotation.
- **Spaced run-in heads stay words of their paragraphs** (scans.md): "Definition des Beispiels.", "Nachweis der ausnahmslosen Konvergenz ...", "Nachweis, daß der Realteil ...", "a) Definition und Eigenschaften der M_ν.", "b) Divergenzbeweis für ...", "Zusatz zu Abschn. III, § 1, Abs. 2:".
- **Riesz's quotation** (PDF 131) is printed in „ … “ and runs across the two displays (37) and (38). It is a `blockquote` without the quotation marks, since a `q` cannot hold displays.
- **Footnotes on headings.** Footnotes 14, 16 and 18 are printed on theorem headings. Each is hung on the first word or words of the statement.
- **Footnote marks at the end of a display** (8 on PDF 125, 26 on PDF 134) are placed straight after the display.
- **Footnotes of several paragraphs** (7, 12, 17, 20, 23, 29, 32) are joined into one, since `fn` holds no `p`.
- **Displays inside footnotes.** Footnotes 27 (PDF 136, three displays) and 32 (PDF 139, three displays) contain displays. The schema allows no `md` in `fn`, so they are `<m>\displaystyle …</m>`, with a comment. As a result, PDF 136 and 139 have three displays fewer as `md` than the page shows. Every other page's display count matches.
- **Footnote marks printed more than once:**
  - Mark 9 ("Dies Wort ist unnötig, falls a = b") is printed six times: PDF 126 twice, 127 twice, 129 (in fn 17) and 130. It is attached at its first mark, with comments at the others.
  - Mark 18 is printed on PDF 124 ("ausgesprochener¹⁸)") and on the theorem heading on PDF 129. It is attached at PDF 129, where it stands in the footnote sequence (between 17 and 19), with a comment on PDF 124.
  - Mark 35 is printed twice on PDF 141; it is attached at the first.

## Readings a reviewer should check

- **PDF 123, fn 6:** "S. 113—120". The third digit is worn. On the zoom it reads as 3, while both OCR texts read "118". Kept as 113, with a comment.
- **PDF 125:** the second line of the estimate, first term. Read as `m^2/(½m)^3`. The exponents are tiny and worn: the numerator could be read as ²/³ and the denominator as ³/². Commented in the source.
- **PDF 124:** in Hilfssatz 2, the lower limit of J_m's integral is a worn ε (upper limit 2π − ε). In fn 7, λ''(t) has two primes.
- **PDF 126, fn 12:** ϱ''''(t), four primes, read at 600 dpi.
- **PDF 136, fn 27:** M_ν = 2^{ν^5} − 1. The exponent of ν is tiny; it is read as 5, as in the factor ((ν+1)^5 − ν^5) further on.
- **PDF 129, fn 18:** "S. 89" (Tesseract read "S. 9" / "S. »9").

## What looks wrong in the original (kept as printed, each with an `As printed` comment)

- **PDF 132, display (2):** "∑_{n=1}^∞ 1/m_ν divergiert". The subscript reads as ν beside the summation index n; m_n is meant. The glyph is small: please confirm on the scan.
- **PDF 133, proof of Satz I:** "ist die Reihe 𝔗(x) nach dem Dirichletschen Kriterium gleichmäßig konvergent". This should be 𝔗_0(x). The page shows no subscript 0.
- **PDF 134, fn 25:** "m{β(α) = ∞}". Fn 23 writes β(x), and x is meant. The letter is the rounded α shape.

## Faint or broken marks (kept at the sensible reading, not questions)

- PDF 124, fn 7: "Wesentlichen", with the final n broken.
- PDF 131: "sondern auch", where the "au" is faint.
- PDF 124: J_m(x), whose closing parenthesis is broken.

## Not misprints

- PDF 127, fn 15: "a. a. S." is the abbreviation "an angeführter Stelle", as printed.
- PDF 125: "dass", printed with ss.
- PDF 127: "dieselbe Summe f(x) zugehört" (singular verb), as printed.
- PDF 129, fn 20: "Übrigens"; the Ü is worn.
- PDF 139: "nirgends-/beschränkte" is hyphenated at a line end and joined as "nirgendsbeschränkte". The compound does not occur elsewhere; fn 34 has the phrase "nirgends beschränkt".
- PDF 138, display (4): "posi-/tiven" is hyphenated across the two lines of the braced statement. It is written "mit / positiven" at a word boundary.

## References

- **Inside the entry**, these are `xref`s:
  - Hilfssatz n, Hauptsatz, Satz I/II, Satze von Hobson;
  - § n, to the subsection in the same Abschnitt (fn 27's "vgl. § 1" points to II § 1);
  - equation numbers, to the display in the same Abschnitt;
  - Fußnote 12, Fußnote 23), "vorigen Fußnote" (fn 32);
  - "Zusatz am Schluß", and "Abschn. III, § 1, Abs. 2", which points to the paragraph "Es scheint bisher nicht bemerkt …".
- **"des vorigen Hilfssatzes" and "des vorigen Satzes"** are left as plain words.
- **No references to other entries** of the book.
- **External works** are cited only in footnotes; journal and book titles are in `pubtitle`. Riemann's memoir, the article titles, Rajchman's and Steinhaus's Polish titles, and Pringsheim's article are plain text. Riesz's article title in the text of II § 1 is printed in italics and is set as `em`.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| Abschnitt I | 1 | neder-1921-section-riemann |
| Abschnitt II | 2 | neder-1921-section-riesz-frage |
| Abschnitt II, § 1–§ 4 | 2.1–2.4 | neder-1921-subsection-fragestellung, -teilintervall, -cantor-menge, -beispiel |
| Abschnitt III | 3 | neder-1921-section-groessenordnung |
| Abschnitt III, § 1–§ 5 | 3.1–3.5 | neder-1921-subsection-plancherel, -bezeichnungen, -reduktion, -divergente-potenzreihe, -koeffizienten-wahl |

Every reference to a § inside the entry is an `xref` with the printed text "§ n". No other entry refers to these divisions.

## Conventions to add

- ε (the open, lunate epsilon of this typeface) → `\varepsilon`.
- ϱ (curly rho, Neder PDF 125–128) → `\varrho`.
- Fraktur ℜ / ℑ for real and imaginary part (Neder PDF 138) → `\Re`, `\Im`.
- A primed sum Σ′ → `\sideset{}{'}\sum`.
- A display inside a footnote → `<m>\displaystyle …</m>` with a comment, since `fn` cannot hold `md`.
- The serif at the upper right of this typeface's Σ looks like a prime. A prime is read only where a separate stroke stands clear of the Σ (compare the two sums on PDF 126).
