# Repository Guidelines

## Project Structure & Module Organization

This repository contains Zaifeng Pan’s academic website, built with Jekyll and the al-folio theme.

- `_pages/` contains primary pages; edit `_pages/about.md` for homepage content.
- `_bibliography/papers.bib` supplies publications; `_data/` stores structured YAML data.
- `_posts/`, `_news/`, `_projects/`, and `_books/` contain blog and collection content. Check `_config.yml` before assuming a collection is enabled.
- `_layouts/` and `_includes/` contain Liquid templates; `_sass/` contains styles; `_scripts/` and `assets/js/` contain JavaScript.
- `assets/` holds images, PDFs, and other static files; `_plugins/` contains Ruby build extensions.
- `_config.yml` configures the site; `.github/workflows/` defines automation. `_site/` is generated output: edit source files instead.

## Build, Test, and Development Commands

Run commands from the repository root:

- `docker compose up` — preferred local preview at `http://localhost:8080`.
- `docker compose up --build` — rebuild the container after dependency or Dockerfile changes.
- `bundle install` — install Ruby dependencies for native development; see `INSTALL.md` for prerequisites.
- `bundle exec jekyll serve` — native preview at `http://localhost:4000`.
- `JEKYLL_ENV=production bundle exec jekyll build` — generate the production site in `_site/`.
- `npm ci` — install pinned formatting dependencies.
- `npx prettier . --check` — run the CI formatting check. Use `npx prettier --write <file>` to format changed files.

## Coding Style & Naming Conventions

Use two-space indentation in YAML, Liquid, JavaScript, SCSS, and Ruby, following surrounding code. Prettier uses the Shopify Liquid plugin, a root print width of 150, and ES5 trailing commas; respect nested configuration and ignore files. Preserve YAML front matter on content pages. Name posts `YYYY-MM-DD-descriptive-title.md`; use descriptive lowercase names for new assets. Pre-commit hooks check whitespace, final newlines, and YAML syntax.

## Testing Guidelines

There is no unit-test framework, test naming convention, or coverage threshold. Build the site and preview affected pages at desktop and mobile widths; verify links, images, publication entries, and light/dark themes. CI checks formatting and generated-site links with Lychee; Axe accessibility checks run manually. The source-link workflow is restricted to upstream al-folio.

## Commit & Pull Request Guidelines

History uses short subjects such as `add moments` and `fix Gemfile.lock`, without enforced prefixes. Prefer concise, descriptive subjects over generic `update`. Target `master`; include the purpose, affected pages, validation performed, and screenshots for visual changes. Follow `CONTRIBUTING.md`: link an issue for features or bug fixes; minor documentation changes can go directly to a PR. Keep generated `_site/` files out of commits.
