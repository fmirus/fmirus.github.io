# fmirus.github.io

Personal website of Florian Mirus: https://fmirus.github.io

The site is entirely in English and based on the Jekyll theme [al-folio](https://github.com/alshedivat/al-folio).
It replaces the former two-part site (this home page plus the `vitae` repository for the CV).

## Where to find what

| Page | File |
| --- | --- |
| About (home page) | `_pages/about.md`, profile photo `assets/img/prof_pic.jpg` |
| CV | `_data/cv.yml` (content), `_pages/cv.md` (page) |
| Publications | `_bibliography/papers.bib`, patents in `_bibliography/patents.bib` |
| Projects | one file per project in `_projects/` |
| News | one file per entry in `_posts/` (file name `YYYY-MM-DD-title.md`) |
| Contact links | `_data/socials.yml` |
| General settings | `_config.yml` |
| Accent colour (light theme) | end of `assets/css/main.scss` |

The publication list is derived from a private master BibTeX file (internal fields removed).
When adding a publication, keep both files up to date.

## Old URLs

- `/vitae/` redirects to `/cv/`, `/news.html` to `/news/`, `/projects.html` to `/projects/` (files in `_pages/redirects/`).
- Old blog posts keep their URL (`/title.html`) because `permalink: /:title.html` is set in `_config.yml`.
- `/vitae/static/docs/diploma_thesis.pdf` is kept as a copy under `vitae/static/docs/`.
- The old `vitae` repository is unpublished and archived; otherwise GitHub Pages would serve it at `/vitae/` instead of the redirect.

## Deployment

A push to `main` triggers the GitHub Actions workflow `.github/workflows/deploy.yml`.
It builds the site and pushes the result to the `gh-pages` branch, so GitHub Pages must be set to "Deploy from a branch: gh-pages / (root)" under Settings → Pages.
Pull requests against `main` only run the build as a check; they do not deploy.
Third-party libraries and fonts are downloaded at build time and served by GitHub Pages itself (`third_party_libraries.download: true`); there is no tracking.

## Local preview

Requirements: Ruby 3.2 or newer with Bundler and the Ruby headers (on Ubuntu/WSL: `sudo apt install ruby-full build-essential zlib1g-dev`), ImageMagick (`convert`).

```sh
bundle config set --local path vendor/bundle
bundle install
LANG=C.UTF-8 bundle exec jekyll serve
```

Then open http://localhost:4000 in the browser; changed files are rebuilt automatically.
Changes to `_config.yml` require restarting `jekyll serve`. After a deployment, reload with Ctrl+F5 if the browser still shows an old page.
