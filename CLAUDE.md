# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

A minimal static HTML site created in March 2016. The entire project consists of two files:

- `README.md` — project title only
- `index.html` — a single HTML file containing `'ello world`

There are no dependencies, build tools, frameworks, or tests.

## Repository Structure

```
asianbabies/
├── CLAUDE.md       # this file
├── README.md       # project title
└── index.html      # sole HTML page
```

## Branches

| Branch | Purpose |
|--------|---------|
| `master` | Primary branch |
| `gh-pages` (remote) | GitHub Pages deployment |

## Development Workflow

Since there is no build system or tooling:

1. Edit `index.html` directly.
2. Commit changes with a descriptive message.
3. Push to the appropriate branch (`master` for source, `gh-pages` for deployment if applicable).

## Conventions

- Plain HTML only — no JavaScript frameworks, CSS preprocessors, or templating engines are in use.
- No linter, formatter, or test runner is configured.
- Keep changes minimal and self-contained given the static nature of the project.

## Deployment

The presence of an `origin/gh-pages` remote branch indicates the site is (or was) hosted via **GitHub Pages**. To deploy, push the relevant HTML to the `gh-pages` branch.

## What Not to Do

- Do not introduce a build system or package manager unless explicitly requested.
- Do not add test infrastructure — there is nothing to test in a static page of this size.
- Do not create additional source files unless the project scope clearly expands.
