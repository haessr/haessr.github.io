# Haess Builds

Source of [haessr.dev](https://haessr.dev): a Jekyll portfolio and blog with a brutalist style, published with GitHub Pages from `main`.

## Run it locally

Requires Ruby and Bundler.

```bash
bundle install
bundle exec jekyll serve
```

The site is served at <http://localhost:4000>. The `Gemfile` uses the `github-pages` gem, so local builds use the same versions as [GitHub Pages](https://pages.github.com/versions/).

## Where things live

| Path | Content |
|---|---|
| `_config.yml` | Site settings, author, social links and CV links |
| `_data/projects.yml` | Projects shown on the About page (`hidden: true` hides one) |
| `_pages/` | About, Tags and 404 pages |
| `_posts/` | Blog posts |
| `_layouts/`, `_includes/` | Templates |
| `_sass/`, `assets/` | Styles and static files |
| `llms.txt`, `projects.json`, `robots.txt` | Machine-readable content for agents and crawlers |
| `STYLEGUIDE.md` | Design system, not published to the site |

## Credits

Based on the [Tale](https://github.com/chesterhow/tale) theme by Chester How, under the MIT license (see `LICENSE`).
