# Emmy Noether — Mathematical works in English

An English translation of the collected mathematical works of Emmy Noether (1882–1935): papers 1–43, the lectures
*Algebra der hyperkomplexen Größen* (winter semester 1929/30) written up by M. Deuring, and H. Kapferer's paper with
its supplement written jointly with E. Noether, followed by the bibliography and the lists of short communications,
book reviews and books produced with Emmy Noether's participation. The edition is published as PDF and as editable
LaTeX.

**New on 23 December 2026: thirty-three papers, unstiffened and revoiced.** The English of the complete edition is accurate, but often stiff, and it does not always sound like Emmy Noether. Papers 1–16, 18–31, 33, 35 and 36 have been translated again from the German, so that her voice comes through; the meaning is the same. They stand beside the German in one linked book:
[**PDF, 636 pages**](https://github.com/KokunoYumeto/emmy-noether/releases/download/noether-selected-2026-12-24/noether-selected-papers-1907-1930-german-english.pdf) ·
[LaTeX (ZIP)](https://github.com/KokunoYumeto/emmy-noether/releases/download/noether-selected-2026-12-24/noether-selected-papers-1907-1930-german-english-latex.zip) ·
[before and after, side by side](https://github.com/KokunoYumeto/emmy-noether/releases/download/noether-selected-2026-12-24/noether-before-and-after.pdf) ·
[release](https://github.com/KokunoYumeto/emmy-noether/releases/tag/noether-selected-2026-12-24)

The complete edition, papers 1–43 with the lectures and Kapferer's paper, still has the first English:

[**Read the base text — PDF, 463 pages**](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/01-noether-en-base.pdf) ·
[Text with emendations — PDF, 468 pages](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/04-noether-en-emendations.pdf) ·
[All files of the edition](https://github.com/KokunoYumeto/emmy-noether-en/releases/tag/noether-en-2026-11-15-r2)

[Working LaTeX (ZIP)](working-texts/noether-en.zip) · [Edition notes](https://github.com/KokunoYumeto/emmy-noether#known-differences-between-editions)

Two working texts of the emended edition contain alternative readings of footnotes in Papers 2, 4, 5, 13 and 40. Footnote numbering in some published papers continues from the preceding paper.

## How this was made: AI's failure modes, and what we do about them

The original works are by Emmy Noether and the authors named in each text. Kurt Hentzelt is the author of Paper 22, edited by Noether. B. L. van der Waerden wrote up her lectures for Paper 34. Max Deuring recorded the lectures of 1929/30. Each contribution has its own rights history.

The translation and typesetting are AI-produced. The German printing is the reference for notation, formulas and footnotes. The translation has no comprehensive human review. See the [editorial account](https://github.com/KokunoYumeto/emmy-noether#how-this-was-made-ais-failure-modes-and-what-we-do-about-them) and the [paper-by-paper qualifications](https://github.com/KokunoYumeto/emmy-noether#known-differences-between-editions).

## How it was made

The English text is AI-translated, mostly by GPT-5.6 Sol (OpenAI Codex, reasoning effort ultra), from
the project's AI-transcribed German text of the original printings, edition NOETH-DE-ED-0021. Corrections and
typesetting were produced by OpenAI Codex — GPT-6 Astra, Ultra effort, on 23–24 October 2026, and by Claude Opus 5.5
(Anthropic, effort max) on 26–27 October 2026, which compared formulas with the German text as printed. The build program was written by OpenAI Codex — GPT-6 Astra, Ultra effort, on 24 October 2026.

## Status

The edition contains all the works listed above. The translation has not been reviewed by a person, and errors may
remain; a few formulas may still follow the earlier German transcription where the translation words a passage in its
own way. Corrections are welcome through the [issues page](https://github.com/KokunoYumeto/emmy-noether-en/issues).

## Contents and where to start

The edition has two text layers, each as a PDF, a single editable LaTeX file and a source archive:

| Text layer | PDF | LaTeX | Sources |
|---|---|---|---|
| Base text: keeps the readings of the original printings; editorial notes discuss the readings in question | [PDF, 463 pp.](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/01-noether-en-base.pdf) | [LaTeX](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/02-noether-en-base.tex) | [ZIP](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/03-noether-en-base-sources.zip) |
| Text with emendations: applies the editorial corrections, each explained in an editorial note | [PDF, 468 pp.](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/04-noether-en-emendations.pdf) | [LaTeX](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/05-noether-en-emendations.tex) | [ZIP](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/06-noether-en-emendations-sources.zip) |

[SHA-256 checksums](https://github.com/KokunoYumeto/emmy-noether-en/releases/download/noether-en-2026-11-15-r2/07-noether-en-SHA256SUMS.txt).
The same files are in [`editions/2026-10-24-r2/en/`](editions/2026-10-24-r2/en/).

To build a PDF: the single LaTeX file contains every source file with its preamble. The Python program
[`build.py`](editions/2026-10-24-r2/en/build.py) extracts the files, compiles them with XeLaTeX and joins the PDFs in
reading order; it needs Python 3, pypdf and the TeX packages and fonts named in the preambles. The ZIP archive holds
the same sources in their original structure, with the build program.

The edition of August 2026 is kept in [`reader/`](reader/) (linked PDF) and [`source/`](source/) (LaTeX), with its
check records in [`evidence/`](evidence/). The German text and the editions in other languages are listed on the
[central page](https://kokunoyumeto.github.io/emmy-noether/), together with the known differences between the editions.

## Sources and credits

- The mathematical works are by Emmy Noether and the co-authors named in them: Werner Schmeidler (Paper 17), R. Brauer
  (Paper 32), and R. Brauer and H. Hasse (Paper 38). The 1929/30 lectures were written up by M. Deuring. Work 45 is by
  H. Kapferer, with a supplement written jointly with E. Noether. Original publication details, signatures and
  citations are given in the texts.
- The translation was made from the German edition NOETH-DE-ED-0021 (source SHA-256
  `0B7ED4189AA4AB46C4879DC7CC31C55DFFC20DA2C13C17CDE8FA6BE6897F21C9`). The reference for its formulas is the German source text
  compared page by page with the printed originals,
  [release noether-de-2026-10-26](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/tag/noether-de-2026-10-26).

## Rights

Noether’s own texts published in her lifetime are out of copyright under the usual EU term. In the United States, publications through 1930 are in the public domain. Later publications require individual assessment and may carry a 95-year term. To the extent the publisher holds any rights in the AI-produced translation, corrections and typesetting, they are dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The lectures written up by M. Deuring, the work of H. Kapferer and the contributions of the named coauthors are not covered by this statement; their rights remain with their authors or heirs.