This is a repo for my personal site.

- The professional pages (`index.html`, `404.html`) are plain static HTML/CSS,
  no build step, no dependencies.
- The `/writing/` blog section is built with Jekyll: posts live in `_posts/`
  as Markdown files and are rendered to HTML on push. GitHub Pages builds
  this automatically.
- The `/arxiv/` digest page reads `assets/data/arxiv.json`, which is
  regenerated on every deploy by `.github/workflows/pages.yml` (via
  `scripts/fetch_arxiv.py`) and is gitignored — it's never committed. If it's
  missing, the page's category search has nothing to load and silently does
  nothing.
- The `/zoo/` section is a Jekyll collection of animations and pictures.
  Each exhibit is one file in `_zoo/` (its file name becomes the URL,
  `/zoo/<name>/`) with front matter `title`, `date`, `description` and,
  optionally, `thumbnail` (a path prefix: the index shows
  `<thumbnail>-light.png` or `<thumbnail>-dark.png` by theme, 4:3, kept in
  `assets/zoo/`). The body is HTML that goes inside the site's header and
  footer; scope its CSS (e.g. under `.exhibit`) so it doesn't restyle the
  site, and wrap it in `{% raw %}` if it contains `{{`, `{%` or `{#`.

To preview locally:

```
bundle install
python3 scripts/fetch_arxiv.py
bundle exec jekyll serve
```
