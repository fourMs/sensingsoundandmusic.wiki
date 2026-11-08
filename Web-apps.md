# Web apps

The interactive examples are small browser apps in `book/apps/`, one folder per app with a single `index.html` holding its CSS and JavaScript. They use the Web Audio API and, where needed, the camera and microphone; most make no external requests. `hand-synth` loads MediaPipe and its hand model from public hosts when started.

`book/apps/README.md` describes the folder and `book/apps/README-content.md` describes the apps one by one. The first of them, the video visualiser, was adapted from [VideoViz](https://github.com/alexarje/videoviz) (GPL-3.0), vendored here until October 2026.

## Deployment

The build does not process the apps. The deploy workflow and `scripts/verify-book-build.sh` copy `book/apps/` into `_build/html/apps/`, so every app is served at a stable address of the form

    https://fourms.github.io/sensingsoundandmusic/apps/<folder>/

and the chapters link to those addresses. An app's folder name is therefore part of its public address; rename with care and update the links in the notebooks (`grep -o 'apps/[a-z0-9-]*/' book/*.ipynb | sort -u` lists what is linked).

## Testing

Open the app from a local server rather than from the file system, since microphone and camera access need a secure context (`localhost` counts). Browsers also require a user gesture before audio starts, so every app has a start control. Test with sound on and a real camera or microphone; a headless check can only confirm that the page loads and the controls exist.

## Adding an app

Copy an existing folder as a template, keep everything in one `index.html`, give it a short lower-case folder name with hyphens, add a line to `README-content.md`, and link it from the chapter's "Explore interactively" box and from the chapter's row in the revision table at the end of machine listening.
