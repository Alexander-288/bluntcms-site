# bluntcms-site

The website for [BluntCMS](https://github.com/Alexander-288/bluntCMS), served at <https://alexander-288.github.io/bluntcms-site/>.

One static page: `index.html` and `style.css`, no build step. GitHub Pages serves the `main` branch root, so whatever is on `main` is live.

## Working on it

Serve the folder with any static server, for example:

```bash
python -m http.server 4180
```

Then open <http://localhost:4180/>.

## Where things come from

- `assets/shots/`: the editor screenshots from the BluntCMS repo's `docs/images/`.
- `assets/fonts/`: Geist, under the SIL Open Font License (`OFL.txt`).

Keep the page honest: update the screenshots and the edition list when BluntCMS changes.

## License

MIT, see `LICENSE`.
