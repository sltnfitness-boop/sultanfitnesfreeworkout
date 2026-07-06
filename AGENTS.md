# AGENTS.md

## Cursor Cloud specific instructions

This repository is a single static HTML advertisement graphic (`sultan_fitness_ad_v2.html`), a self-contained 500x500 "Sultan Fitness" ad. There is no build system, package manager, backend, or automated tests.

- **Dependencies:** None. The only external resource is Google Fonts loaded via CDN `@import`, which requires network access to render the intended fonts (the layout still works without it).
- **Run (dev):** Serve the file over HTTP and open it in a browser, e.g. `python3 -m http.server 8000` from the repo root, then visit `http://localhost:8000/sultan_fitness_ad_v2.html`. Opening the file via `file://` also works, but a local server avoids CDN/CORS quirks.
- **Lint/test/build:** Not applicable — there are no configured lint, test, or build commands.
