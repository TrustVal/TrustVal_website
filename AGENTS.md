# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **static GitHub Pages site**, not a build-based application:

- `index.html` — the entire site (a single static page with a self-download link).
- `Data-Plant-small.json`, `Data-Plant-medium.json`, `Data-Plant-large.json` — large (~23 MB each) plant/flare sensor datasets. They are not referenced by `index.html`; they are just data files served statically.

There is **no package manager, build step, lint config, or test suite** — nothing to install. Node 22 and Python 3.12 are available on the VM.

### Run it (development)

Serve the repository root with any static file server, e.g.:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. The page and the `Data-Plant-*.json` files are served directly.

### Notes / gotchas

- Lint/test/build: none exist. "Running the app" means serving the static files and loading the page in a browser.
- The JSON datasets are large; avoid reading them in full unless necessary.
