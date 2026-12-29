# Notes: razmadze-1921

## What was done
- Pass 1: read PDF 121–122 (printed 115–116) with the OCR text. The entry begins at its heading
  on PDF 121 (page to itself) and ends on PDF 122 with "(Eingegangen am 15. 2. 1921.)"; the next
  entry (neder-1921) begins on PDF 123. Manifest written.
- Pass 2: prose from the OCR, checked line by line against zooms; all mathematics read from zooms
  (300–900 dpi). Page comments for page 115 (PDF 121) and 116 (PDF 122).
- Pass 3: `./scan validate`: clean, every reference has its target.

## Counts
8 displays (PDF 121: 3; PDF 122: 5, of which (1) and (2) numbered); 1 theorem; 0 footnotes, 0 figures.

## Judgments for the reviewer
- PDF 121, theorem statement: "M(x), N(x)": the mark between them is faint (a speck); read as a
  comma. Doesn't change the meaning.
- PDF 121, "φ(z) ≡ 0 in (x₁, x)": the bars of the sign are worn; read as ≡, matching
  "N(x) ≡ 0", "M(x) ≡ 0" on PDF 122.
- PDF 121, first term of the last display: the argument of N looks rounder than the other z's;
  at 900 dpi it is a z (tail of z), so N(z).
- PDF 122, display (1): the final "dz" is cut by the edge of the scan; read as dz.
- The "Satz." is marked up as an unnumbered-in-print `theorem` (PreTeXt will print a number). No
  "Beweis" is printed, so the argument is plain paragraphs, not a `proof`.
- The inline integral "grals ∫_{x₁}^{x₂} f(x,y,y′)dx die Eulersche …" (PDF 122) sits in the line
  of text (in-sentence, set with the line), so it is `<m>`, not a display.
- "Du Bois-Reymondschen", split at the line end after "Bois-" (PDF 122): the entry prints
  "Du Bois-Reymondsche" with the hyphen mid-line, so the hyphen is kept. "Inte-grals" joined as
  "Integrals".
- The theorem's variable is x; the argument's integration variable is z, with x then an endpoint.
  Transcribed as printed.

## Looks wrong in the original
Nothing confirmed. (OCR errors such as "Variationsreehnung", "stetise" are the OCR's; the page
prints the words correctly, apart from a worn g in "stetige" on PDF 121.)

## Unreadable
None.

## Renumbered divisions
None.

## Conventions to add
- **ε**: the book's round (open) epsilon in Razmadzé (PDF 121–122) is written `\varepsilon`.
- **≡**: the identity sign ("N(x) ≡ 0", PDF 122) is written `\equiv`.
