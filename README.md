# The Rattle Book

*Contracts, proofs and the arithmetic of a byte*

A short English programming textbook about the December 2026 Rattle research preview. Start with a swimming pool gate that reads 255. Decide what the counter should do next, write down the policy and test the promise against deliberately broken implementations.

[Read the PDF](docs/The-Rattle-Book-XeLaTeX.pdf) · [Edit the complete source](The-Rattle-Book-XeLaTeX.tex)

The ten chapters cover contracts, arithmetic bounds, branches, ownership, mutable references, models, loops and the limits of verification. The 100 exercises match Rattle Academy by number. Each problem set links to its answers.

## Build

Install a TeX Live distribution with XeLaTeX, fontspec, unicode-math, TikZ, fancyhdr, fancyvrb, booktabs, geometry and hyperref. The fonts are Latin Modern Roman, Latin Modern Sans, Latin Modern Math and DejaVu Sans Mono. The last may require the DejaVu fonts package. In a terminal at the root of this project, run

    xelatex -interaction=nonstopmode -halt-on-error -output-directory=docs The-Rattle-Book-XeLaTeX.tex
    xelatex -interaction=nonstopmode -halt-on-error -output-directory=docs The-Rattle-Book-XeLaTeX.tex

The second pass resolves the contents and page links. In an online LaTeX editor, select XeLaTeX and use the single .tex file as the main document. The figures are drawn in TikZ. No external images, Python scripts or shell escape are needed.

For GitHub Pages, publish the docs directory from the default branch. The landing page opens the book directly.

## Scope

Independent community project, unaffiliated with Anthropic. Prepared with AI assistance. The examples illustrate reasoning on paper. Compiling the book does not verify its Rattle or AnTT fragments.

[MIT license](LICENSE)
