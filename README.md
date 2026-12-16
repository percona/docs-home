# Percona documentation home

This repository holds the source of the [docs.percona.com](https://docs.percona.com/) home site. It is built with [MkDocs](https://www.mkdocs.org/) and the [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme.

The site contains:

- The home page and one landing page per product family (MySQL, PostgreSQL, MongoDB, Operators, PMM, utilities, and Percona Lab projects).
- The What's new section: release announcements, with RSS feeds for all products and for each category.
- Indexes for AI agents: `llms.txt`, `llms-full.txt`, `skill.md`, and a markdown copy of every page.

Each product's own documentation lives in its own repository. This site links to it.

## Repository layout

| Path | Contents |
| --- | --- |
| `docs/` | Site pages, CSS, JavaScript, fonts, and images |
| `docs/new/` | The What's new section. Posts are in `docs/new/posts/<category>/`, authors in `docs/new/.authors.yml` |
| `overrides/` | Theme overrides: templates, partials, and custom icons |
| `percona/` | Product logos in SVG |
| `hooks/` | MkDocs hooks that build `llms.txt` and the markdown pages |
| `agents/skill.md` | Agent skill published as `/skill.md` |
| `checks/` | Daily agent-readiness scoring with [AFDocs](https://afdocs.dev/) |
| `tests/` | Tests for `hooks/` and `checks/` |
| `archived/` | Retired pages. They are not part of the build |
| `mkdocs.yml` | Site configuration, plugins, RSS feeds, and navigation |

## Build the site locally

You need Python 3.11 or later.

```sh
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve
```

Open http://127.0.0.1:8000/ in a browser. The site reloads when you save a file.

`mkdocs serve` skips the live lookups that `hooks/llms_txt.py` runs against docs.percona.com. To turn them on, set `LLMS_TXT_OFFLINE=0`.

To build the static site without network lookups, as CI does:

```sh
CI=false LLMS_TXT_OFFLINE=1 mkdocs build --site-dir site
```

`CI=false` keeps the git-committers plugin off, because it calls the GitHub API for every page.

## Add a What's new post

1. Create a markdown file in the folder for its category under `docs/new/posts/`, for example `docs/new/posts/MySQL/percona-server-8.4.13-13-release.md`.
2. Add front matter:

   ```yaml
   ---
   date: 2026-11-30
   description: >
     One or two sentences for search results and the RSS feed.
   authors: [your-github-id]
   categories:
     - MySQL
   tags:
     - Percona Server for MySQL
   ---
   ```

3. Write a level-one heading, then put `<!-- more -->` after the text that should appear in the post list.
4. If you are a new author, add yourself to `docs/new/.authors.yml`.

The current categories are MongoDB, MySQL, Percona Monitoring and Management, Percona Operators, Percona Toolkit, PostgreSQL, and Valkey. Each category folder has its own RSS feed, defined in `mkdocs.yml`. A new category needs its own `rss` entry there.

## Files for AI agents

The build writes these files with `hooks/llms_txt.py` and the `mkdocs-llmstxt` plugin:

| File | Contents |
| --- | --- |
| `/llms.txt` | Every product, its documentation versions, and its install and release notes links |
| `/llms-full.txt` | `/llms.txt` followed by the markdown of this site's pages |
| `/new/llms.txt`, `/new/<year>/llms.txt` | What's new posts, split by year |
| `/skill.md` | A copy of `agents/skill.md` |
| `/<page>/index.md` | Markdown version of each page, starting with a link to `/llms.txt` |

Product details come from the live site, so a product page change can affect `llms.txt`. To check the links and file sizes before you open a pull request:

```sh
python hooks/llms_txt.py --check --out llms.txt
```

## Run tests and linters

The tools for `hooks/`, `checks/`, and `tests/` are pinned with hashes in `requirements-dev.txt`.

```sh
pip install --require-hashes --no-deps -r requirements-dev.txt
ruff check hooks tests
ruff format --check hooks tests
mypy
pytest
```

`pytest` fails when coverage drops below 95%.

## Continuous integration

| Workflow | When it runs | What it does |
| --- | --- | --- |
| `llms-txt.yml` | Pull requests and pushes to `main` that change the site, hooks, or tests; daily | Lints and tests on Python 3.12 and 3.14, builds the site on Python 3.11, and checks the links in `llms.txt` |
| `agent-scores.yml` | Daily | Scores docs.percona.com and each product site with AFDocs. Opens or updates an issue labeled `agent-readiness` when a site drops below its minimum in `checks/agent-scores.json`, and closes it when all sites recover |

## Contribute

Create a branch, make your changes, and open a pull request against `main`. Build the site locally first to check that your pages render.

For questions about Percona products, use the [Percona Community Forum](https://forums.percona.com/).
