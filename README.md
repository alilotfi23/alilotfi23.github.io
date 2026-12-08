# Ali Lotfi — personal website

Bilingual EN / DE portfolio for GitHub Pages. No third-party analytics, no JavaScript dependencies. Public work history and skills are taken from the supplied CV; private contact details and the CV itself are not included.

## Publish

1. Create a public repository named `alilotfi23.github.io` under `alilotfi23`.
2. Upload all contents of this folder to the repository root on `main` (including directories beginning with `_`). Do not upload the enclosing folder or the ZIP itself.
3. Go to Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save.
4. Open https://alilotfi23.github.io after the Pages deployment succeeds.

## Publish articles

Copy `_drafts/article-template.md` into `_posts/YYYY-MM-DD-your-title.md`. Edit title, description and `lang` (`en` or `de`), then write Markdown. Commit to main. GitHub Pages uses Jekyll to render the article and include it automatically in the corresponding language archive. To publish translations, use separate files with distinct slugs, for example `2026-12-08-kubernetes-en.md` and `2026-12-08-kubernetes-de.md`. Drafts are not published.

## Edit the portfolio

`index.html` is English; `de/index.html` is German. Keep both in sync when updating work experience, skills or selected projects. CSS lives in `assets/site.css`. Project cards are curated manually and link to GitHub.

## Preview locally

Run `bundle install` and `bundle exec jekyll serve` with a Ruby/Jekyll installation, or run `python -m http.server 8000` from this folder to preview the static home pages (article pages require Jekyll).