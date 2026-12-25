# Web site of Kernal Studio

Sources of <https://kernal-studio.github.io/>, made with [Hugo](https://gohugo.io).

- `content/<lang>/`: the pages. The texts of the home page are in the front matter of `_index.md`.
- `i18n/<lang>.toml`: the words of the layouts.
- `layouts/`, `static/`: the look.

The manual (`content/<lang>/docs/`) is not here: it is written from the sources of
[Kernal-Studio/docs](https://github.com/Kernal-Studio/docs). To correct it, correct those.

## See the site

With the repositories `docs`, `kernal-studio` and this one, in a folder named `site`, side by side
(`SITE=/path` otherwise):

```bash
docs/scripts/site.sh
hugo server --source site
```

## Publication

Each push to `master` publishes the site (`.github/workflows/site.yml`). It is also published each
night, to follow the manual, and on demand from the Actions tab.
