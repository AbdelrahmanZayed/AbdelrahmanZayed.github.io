# abdelrahmanzayed.github.io

Personal website of Abdelrahman Zayed — https://abdelrahmanzayed.github.io

Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme.

## Editing

| What | Where |
|---|---|
| Bio, photo | `_pages/about.md`, `assets/img/prof_pic.jpg` |
| News | `_news/*.md` (one file per item) |
| Publications | `_bibliography/papers.bib` (`selected = {true}` shows it on the home page) |
| Thumbnails / PDFs | `assets/img/publication_preview/`, `assets/pdf/` |
| CV | `assets/pdf/Abdelrahman_Zayed_CV.pdf` |
| Links, socials | `_data/socials.yml` |

Custom publication fields: `video_min`, `video_long`, `video_long_min` (rendered by `_layouts/bib.liquid`).

## Preview locally

```bash
bundle install
bundle exec jekyll serve --host 127.0.0.1   # http://localhost:4000
```

Pushing to `main` builds the site with GitHub Actions and publishes it to the `gh-pages` branch.
