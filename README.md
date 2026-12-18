# LC-Linkous.github.io

## Description
This repo is a semi-migration from a previous project blog, but not intended to be a full blog. Instead, it is being used to host several tutorials for projects shared on GitHub that have additional hardware or physical components. Academic research and project highlights are also included. 


View the main page here: https://lc-linkous.github.io/

## Layout notes
* `_layouts/default.html` – site chrome (header, nav, sidebar). Pages set `title:` and `nav:` (home, projects, tools, hardware, posts, publications, about) in front matter; `nav` controls the highlighted menu item.
* Link previews and search snippets: each page sets a one-line `description:` in front matter (posts use `summary:`); pages without one fall back to `description` in `_config.yml`. The preview image is `share_image` in `_config.yml` (a 1200×630 JPEG in `media/imgs/share/`); a page can set its own `image:` and `image_alt:`. Use JPEG or PNG for these, not WebP.
* `404.html` – the page-not-found page. `jekyll-sitemap` builds `sitemap.xml`; pages with `sitemap: false` (the 404 page, redirects) are left out.
* `_layouts/page.html` – wraps markdown pages (`tools.md`, `projects.md`, `about.md`) in the same article structure as the HTML pages. Set `title:`, `nav:` and `permalink:` in front matter; no H1 in the body.
* `_layouts/post.html` – wraps posts in `_posts/`. Posts are highlighted under Posts automatically.
* `_layouts/tags.html` – renders `_tags/<tag>.md` as an archive of posts whose `tags:` list contains `tag-name`. Add a new tag by adding a `_tags/<tag>.md` stub with `tag-name: <tag>`.
* `README.md` is excluded from the build (see `exclude:` in `_config.yml`).

## Data files
* `_data/publications.yml`, `_data/news.yml` – source for the Publications page and the home page's "Latest paper" / "Latest news" cards. Newest first within each type; `date` (YYYY-MM-01 for month precision) decides what is "latest".
* `_data/hardware.yml` – source for the Hardware page (`hardware.html`): the cards at the top and the full entries below, in two groups (hardware builds, networking). Each item has a main image, features, facts, links (all optional; a build with no repo just leaves them out), a write-up, and an optional gallery. Images go in `media/imgs/hardware/`; an item without an image shows the tools placeholder.
* `_data/featured.yml` – the three hand-picked image cards in the home page's top row (project, tool, demo). A card whose image file is missing shows the tools placeholder.
* `_data/stats.yml` – GitHub and PyPI numbers for the home page. Written nightly by `.github/workflows/stats.yml` running `scripts/update_stats.py` (standard library only; `GITHUB_TOKEN` is the job token). Commits only when a number changes, then requests a Pages build. Run it on demand from the Actions tab ("Run workflow"). Do not edit by hand. Download counts exclude PyPI mirrors; stars and forks are summed over owned, non-fork repositories. The repos listed per-repo are those named in `featured.yml` plus `EXTRA_REPOS` in the script.

## Adding things
* **Page:** add `name.md` at the root with front matter `layout: page`, `title:`, `nav:` and `permalink: /name/`; add a nav entry in `_layouts/default.html` if it should appear in the menu.
* **Post:** add `_posts/<any folder>/YYYY-MM-DD-slug.md` with `layout: post`, `title:`, `summary:` and `tags: [a, b]`. The URL is `/posts/<slug>/`, taken from the filename after the date, so slugs must be unique and readable (`2025-08-14-tinysa-python-api.md`, not `2025-08-14-post.md`). Folders are for organizing files and do not affect the URL. Posts sort by the filename date, which is also the date shown on the post. No `category:` or `datePosted:` fields are needed.
* **Redirect:** add a file under `_redirects/` with `permalink:` (the old URL) and `redirect_to:` (the new one); see `_redirects/projects-antennacat.md`.
* **Tag:** add `_tags/<tag>.md` containing `layout: tags` and `tag-name: <tag>`. A tag used on a post without a stub is shown as plain text, not a link, until the stub exists.


## References


General examples for using Jekyll on Github:
* https://github.com/javasteve99/jekyll-content-modeling-example
* https://github.com/pages-themes/minimal 


Tagging examples:
* https://www.untangled.dev/2020/06/02/tag-management-jekyll/
* https://www.smashingmagazine.com/2016/02/content-modeling-with-jekyll/
