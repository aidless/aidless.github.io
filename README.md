# aidless.github.io

The GitHub Pages entry point for <https://aidless.github.io/>.

`index.html` is a small redirect page: it forwards visitors to the portfolio
at <https://aidless.github.io/portfolio-site/> (source: the `portfolio-site`
repository) and repeats the main entry points as links in case the redirect
does not fire. There is no build step -- Pages serves the files as they are.

## Files

- `index.html` -- the redirect page
- `LICENSE` -- MIT

## Local preview

Open `index.html` in a browser, or serve the directory:

```bash
python3 -m http.server
```

The redirect target only exists on GitHub Pages, so locally you will land on
the fallback links.
