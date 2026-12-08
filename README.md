# alyssonamaral.github.io

Personal website and blog, built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme.

## Where things live

| What | File |
|---|---|
| Bio, photo, home page | `_pages/about.md`, `assets/img/prof_pic.jpg` |
| Publications | `_bibliography/papers.bib` (add `selected = {true}` to show on the home page) |
| CV page | `_data/cv.yml` |
| Social icons | `_data/socials.yml` |
| News on the home page | `_news/` |
| Blog posts | `_posts/YYYY-MM-DD-title.md` (template with LaTeX examples in `_drafts/post-template.md`) |
| Site settings | `_config.yml` |

## Writing a post

1. Copy `_drafts/post-template.md` to `_posts/2027-01-15-my-post.md`.
2. Edit the header (title, date, description, tags) and write in Markdown. Math: `$$ ... $$`.
3. Commit and push to `main`. The GitHub Action builds and publishes the site in a few minutes.

## Deploy (first time)

1. Create an empty public repository named `alyssonamaral.github.io` on GitHub.
2. Push: `git remote add origin https://github.com/alyssonamaral/alyssonamaral.github.io.git && git push -u origin main`
3. Settings → Actions → General → Workflow permissions → **Read and write permissions**.
4. Wait for the "Deploy site" action to finish (Actions tab). It creates the `gh-pages` branch.
5. Settings → Pages → Deploy from a branch → **gh-pages** / root.

## Custom domain (optional)

Settings → Pages → Custom domain, point the DNS to GitHub, enable "Enforce HTTPS", and update `url` in `_config.yml`.

## Local preview (optional)

Easiest with Docker: `docker compose up`, then open http://localhost:8080. See `docs/INSTALL.md`.
