# Lecture decks (experimental)

One Beamer deck per teaching week, in `beamer/`, ordered to match the book. These are an experiment: they are not built in CI, not published with the site, and not linked from the book, so students do not meet them until they are ready.

Build them by hand when you need them. This writes `weekNN-*.pdf` next to the sources, and the PDFs are gitignored:

    make -C beamer all

You need LaTeX for this: `latexmk` plus `texlive-latex-base`, `texlive-latex-recommended`, `texlive-pictures`, and `lmodern`. On Debian or Ubuntu:

    sudo apt-get install --no-install-recommends \
        texlive-latex-base texlive-latex-recommended texlive-pictures \
        lmodern latexmk

See `beamer/README.md` for the theme settings and per-deck notes.
