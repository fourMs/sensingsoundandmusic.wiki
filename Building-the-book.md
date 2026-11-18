# Building the book

## Environment

A virtual environment in the repository root with the pinned requirements:

    python3 -m venv venv
    venv/bin/pip install -r requirements.txt

`requirements.txt` pins `mystmd`; the deploy workflow installs the same file, so change the pin in one place. The site theme is pinned as well, in `book/myst.yml` (`site.template`, a release of `jupyter-book/myst-theme`), because the theme's `main` branch is fetched afresh on every CI build and in November 2026 it moved ahead of mystmd 1.6.0, which made the build hang until the workflow timeout. Upgrade mystmd and the theme together: raise the pin in `requirements.txt`, point `site.template` at the matching theme release, delete `book/_build/templates/` and build locally before pushing. The notebooks use matplotlib, numpy, scipy, librosa, pandas and music21. LilyPond 2.24 or later is needed for the notation figures and for the Markov tune cell in machine listening (`lilypond --version`).

## Local server

To run the book using a local server:

    cd book
    jupyter book start

## HTML build

To build the HTML version of the book from the committed notebook outputs, which is what CI does:

    cd book
    myst build --html

Or from the repository root, mirroring the deploy workflow including the copy of the apps:

    ./scripts/verify-book-build.sh

Grep the build output for `warn` and `error`; a clean build prints neither. The site lands in `book/_build/html/`, one folder per chapter (`machine-listening/index.html` and so on).

## Executing the notebooks

The deploy workflow does not execute the notebooks. Kernel restarts on shared runners made executed builds unreliable, so the outputs are committed and the build renders them as they are. After changing a code cell, execute the notebook locally and commit the result:

    cd book
    ../venv/bin/jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=600 machine-listening.ipynb

Execution runs in the `book/` directory, so paths in cells are relative to it (`audio/...`, `figures/...`). No cell needs a GPU or a network connection: the model-generated audio is produced beforehand by the scripts in `tools/` and read from `book/audio/` (see [[Generated audio examples]]). The longest notebook, machine listening, executes in a few minutes.

`myst build --html --execute` also works for a fully executed local build, but is not what CI runs.

## Run the build before every push (optional)

To run the same build as CI before `git push`, enable this repository's hooks once:

    git config core.hooksPath .githooks

To push without the check (for a docs-only branch, for instance):

    SKIP_BOOK_VERIFY=1 git push

## CI

Three workflows run on every push to `main`:

- Deploy Jupyter Book (`deploy.yml`): installs the requirements, builds the HTML from committed outputs with `BASE_URL=/sensingsoundandmusic`, copies `apps/` and the beating demo to stable top-level paths, and publishes to the `gh-pages` branch. A 30-minute timeout stops a hung job early.
- Link Check (`linkcheck.yml`): `markdown-link-check` over every Markdown file outside the build and vendored folders.
- Accessibility Check (`accessibility.yml`): builds the site, serves it and runs pa11y over the pages.

A run can be watched with `gh run list --limit 8` and `gh run watch <id>`.

## Notation figures

Scores are LilyPond sources, one folder per chapter (`book/figures/<chapter>/notation/*.ly`), rendered to SVG and embedded with an `{image}` directive. Every source includes the shared `book/figures/notation/common.ily`, which fixes the staff size and line width, and the render script pads every SVG in a folder to the same width (189 mm), so that notation in all chapters has one width and one note size when the book scales the images to the column:

    cd book
    figures/notation/render.sh figures/time-and-rhythm/notation
    figures/notation/render.sh figures/harmony-and-melody/notation

The script fails if a figure is wider than the common width; shorten the music or let it break into a second system rather than raising the width, since the width is what keeps the notation the same size everywhere. Commit the `.ly` sources and the rendered `.svg` files together.

One notation figure is written by a notebook rather than by hand: the Markov tune cell in machine listening writes `figures/machine-listening/notation/markov-tune.ly`, calls the same render script, and the markdown cell after it shows the SVG with an `{image}` directive. Do not edit that source; rerun the cell.
