# fmirus.github.io

Persönliche Website von Florian Mirus: https://fmirus.github.io

Die Seite ist komplett auf Englisch und basiert auf dem Jekyll-Theme [al-folio](https://github.com/alshedivat/al-folio).
Sie ersetzt die frühere zweigeteilte Seite (diese Startseite plus das Repo `vitae` für den Lebenslauf).

## Wo welcher Inhalt steht

| Seite | Datei |
| --- | --- |
| About (Startseite) | `_pages/about.md`, Profilfoto `assets/img/prof_pic.jpg` |
| CV | `_data/cv.yml` (Inhalt), `_pages/cv.md` (Seite) |
| Publications | `_bibliography/papers.bib`, Patente in `_bibliography/patents.bib` |
| Projects | eine Datei pro Projekt in `_projects/` |
| News | eine Datei pro Eintrag in `_posts/` (Dateiname `JJJJ-MM-TT-titel.md`) |
| Kontakt-Links | `_data/socials.yml` |
| Allgemeine Einstellungen | `_config.yml` |
| Akzentfarbe (hell) | Ende von `assets/css/main.scss` |

Die Publikationsliste ist aus `publications/publications.bib` im privaten Repo `application_docs` abgeleitet (ohne Vorlesungsskript, ohne interne Felder).
Bei neuen Publikationen beide Dateien aktuell halten.

## Alte Adressen

- `/vitae/` leitet auf `/cv/` weiter, `/news.html` auf `/news/`, `/projects.html` auf `/projects/` (Dateien in `_pages/redirects/`).
- Alte Blogeinträge behalten ihre Adresse (`/titel.html`), weil `permalink: /:title.html` in `_config.yml` gesetzt ist.
- `/vitae/static/docs/diploma_thesis.pdf` liegt als Kopie unter `vitae/static/docs/`.
- Damit `/vitae/` hier ankommt, muss im Repo `vitae` die GitHub-Pages-Veröffentlichung abgeschaltet sein.

## Veröffentlichung

Ein Push auf `main` (bzw. bis zur Umbenennung `master`) startet den GitHub-Actions-Workflow `.github/workflows/deploy.yml`.
Er baut die Seite und legt das Ergebnis im Branch `gh-pages` ab; GitHub Pages muss deshalb unter Settings → Pages auf „Deploy from a branch: gh-pages / (root)“ stehen.
Externe Bibliotheken und Schriften werden beim Bauen heruntergeladen und von GitHub Pages selbst ausgeliefert (`third_party_libraries.download: true`), es gibt kein Tracking.

## Lokal ansehen

Voraussetzungen: Ruby 3.3 mit Bundler, ImageMagick (`convert`).

```sh
bundle config set --local path vendor/bundle
bundle install
LANG=C.UTF-8 bundle exec jekyll serve
```

Danach im Browser http://localhost:4000 öffnen; Änderungen an Dateien werden automatisch neu gebaut.
