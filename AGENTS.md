# AGENTS.md

Personal business-card site served by GitHub Pages at https://nmiroshnichenko.github.io/.

## How the site is built

- GitHub Pages builds the `main` branch (root folder) with its built-in Jekyll. There is no local build
  toolchain and no GitHub Actions workflow; pushing to `main` deploys in about a minute.
- Content lives in Markdown. The owner edits it from a phone (GitHub Mobile app) or in the visual editor
  of Pages CMS (https://app.pagescms.org), so content files must stay plain Markdown with YAML front matter.

## Files

| Path | Purpose |
| --- | --- |
| `index.md` | Home page content: front matter (`title`, `full_name`, `initials`, `photo`, `tagline`, `notice`, `links`) plus a Markdown body. |
| `_layouts/default.html` | The only layout. All styling and HTML live here; it renders the front matter fields and `{{ content }}`. |
| `_config.yml` | Jekyll config: default layout for every page, and files excluded from publishing. |
| `.pages.yml` | Pages CMS config: which files are editable and which fields the editor shows. |
| `hosting.html` | Standalone English page comparing free hosting options. Plain HTML, no front matter, not edited via the CMS. |
| `README.md` | Russian how-to (its public copy lives in the template repo https://github.com/nmiroshnichenko/business-card-template; keep both in sync): GitHub account, repo from template, Pages, Pages CMS, collaborators, custom domain. Excluded from publishing. |
| `assets/images/` | Uploads from Pages CMS (created on first upload). |

## Rules

- Do not use Jekyll-reserved page variables as field names (`name`, `path`, `url`, `content`, `date`, `id`, `dir`, `excerpt`).
- Keep HTML out of `index.md` and other content files; put markup and styles in `_layouts/default.html`.
- When you add, rename or remove a front matter field, update all three places together:
  the content file, `_layouts/default.html`, and `.pages.yml`.
- New repo-only files (notes, docs) must be added to `exclude:` in `_config.yml`, or Jekyll will publish them.
- Pages must work at phone width and in both light and dark mode (colors are CSS variables on `:root`).
- Site text is in Russian unless stated otherwise; `hosting.html` is in English.

## Checking a deploy

```sh
gh api repos/nmiroshnichenko/nmiroshnichenko.github.io/pages/builds/latest --jq '.status, .error.message'
curl -s https://nmiroshnichenko.github.io/ | head
```

## Git

- Remote uses SSH (`git@github.com:nmiroshnichenko/nmiroshnichenko.github.io.git`); the default branch is `main`.
- Edits made in Pages CMS or GitHub Mobile are committed straight to `main`, so pull before working locally.
