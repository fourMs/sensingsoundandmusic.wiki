# Sensing Sound and Music — developer wiki

Technical documentation for the [Sensing Sound and Music](https://fourms.github.io/sensingsoundandmusic/) e-book ([source repository](https://github.com/fourMs/sensingsoundandmusic)). The content itself, its style and its teaching use are documented elsewhere; this wiki is about how the book is built and maintained.

- [[Building the book]] — local server, HTML builds, executing the notebooks, CI, git hooks, notation figures
- [[Notebook conventions]] — hidden code, self-contained cells, committed outputs, embedded audio, scripted edits, metrics
- [[Generated audio examples]] — the Coltrane excerpt, its Demucs and RoFormer stems, the MusicGen and RAVE clips, and how to regenerate them on a GPU
- [[Web apps]] — the browser apps under `book/apps/` and how they are deployed
- [[How the book is written]] — the iteration between teachers, students, colleagues and AI agents that produces the text, and what it leaves in the repository

The book is written with [Jupyter Book](https://jupyterbook.org/) v2 (the `myst` engine) and compiles to HTML; the [HTML build](https://fourms.github.io/sensingsoundandmusic/) is the deployed one. Each chapter is a Jupyter notebook whose code cells make the figures and audio players, with the code hidden in the rendered page. The WebAudio apps in `book/apps/` are part of the repository and are deployed as separate pages under `/apps/`, linked from the chapters.
