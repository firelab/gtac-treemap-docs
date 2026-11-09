# gtac-treemap-docs

Minimal GitHub Pages site for TreeMap documentation.

## What this repo is

This repository hosts markdown-based documentation for the `gtac-treemap` project.

## Local structure

- `_config.yml`: GitHub Pages / Jekyll configuration
- `index.md`: docs home and section index
- `01-intro.md` through `09-references.md`: section pages matching the docs outline

## Publishing

This repository is set up for GitHub Pages with Jekyll using a built-in theme.

In GitHub:

1. Go to `Settings` -> `Pages`.
2. Set `Source` to deploy from `main` branch `/ (root)`.
3. Save.

GitHub Pages will build and publish all markdown files automatically.

## Local preview (optional)

If you want to run Jekyll locally:

1. Install Ruby and Bundler.
2. Run `bundle exec jekyll serve` in this repo.

For a minimal markdown-only workflow, you can also edit and preview directly in GitHub without local Jekyll.
