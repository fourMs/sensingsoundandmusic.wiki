# Building the book

## Local server

To run the book using a local server:

    cd book
    jupyter book start

## HTML build

To build the HTML version of the book:

    cd book
    myst build --html

For a full local build with executed notebooks (as in CI), use:

    cd book
    myst build --html --execute

Or from the repository root:

    ./scripts/verify-book-build.sh

## Run notebook execution before every push (optional)

CI already runs `myst build --html --execute` on `main`. To run the same check locally before `git push`, enable this repository's hooks once:

    git config core.hooksPath .githooks

To push without the check (e.g. a docs-only WIP branch):

    SKIP_BOOK_VERIFY=1 git push

## Notation figures

Scores are LilyPond sources, one folder per chapter (`book/figures/<chapter>/notation/*.ly`), rendered to SVG and embedded with an `{image}` directive. Every source includes the shared `book/figures/notation/common.ily`, which fixes the staff size and line width, and the render script pads every SVG in a folder to the same width (189 mm), so that notation in all chapters has one width and one note size when the book scales the images to the column:

    cd book
    figures/notation/render.sh figures/time-and-rhythm/notation
    figures/notation/render.sh figures/harmony-and-melody/notation

LilyPond 2.24 or later is required (`lilypond --version`). The script fails if a figure is wider than the common width; shorten the music or let it break into a second system rather than raising the width, since the width is what keeps the notation the same size everywhere. Commit the `.ly` sources and the rendered `.svg` files together.
