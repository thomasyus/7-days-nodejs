# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **static documentation site** — "七天学会NodeJS" (7 Days of Node.js), an Alibaba-authored beginner Node.js tutorial.

### Key facts

- **No dependencies**: No `package.json`, no build system, no package manager. The repo contains only Markdown source files, an HTML template (`index.tpl`), and a pre-built `index.html`.
- **No tests or linting**: There are no automated tests or lint configurations.
- **No build step needed**: `index.html` is pre-compiled and checked into the repo. It is fully self-contained with inline CSS and JS.

### Running the site locally

Serve the repo root with any static HTTP server:

```sh
python3 -m http.server 8080
```

Then open `http://localhost:8080/index.html` in a browser.

### Rebuilding index.html (optional)

If Markdown source files in `section/` or the template `index.tpl` are modified, `index.html` can be regenerated using the [天书 (tianshu)](https://github.com/nqdeng/tianshu) tool. This is rarely needed since `index.html` is committed.
