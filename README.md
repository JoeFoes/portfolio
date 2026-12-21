# Justin Chu — Portfolio

My personal portfolio site. First-year math student who loves hockey and
stats. Built with plain HTML, CSS, and JavaScript — no build step, no
dependencies — and deployed on GitHub Pages.

## Features

- Responsive layout (mobile, tablet, desktop)
- Dark / light theme toggle that remembers your choice
- Smooth scrolling and on-scroll reveal animations
- Accessible: skip link, ARIA labels, keyboard-friendly nav, reduced-motion support

## Project structure

```
portfolio/
├── index.html      # Page content & structure
├── styles.css      # Design tokens, layout, themes
├── script.js       # Theme toggle, mobile nav, scroll reveal
└── .github/workflows/deploy.yml   # Auto-deploy to GitHub Pages
```

## Run locally

Open `index.html` in a browser, or serve it:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Push this folder to a GitHub repo.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Push to `main` — the included workflow deploys automatically.

The site goes live at `https://<username>.github.io/<repo>/`. To host it at
the root (`https://<username>.github.io/`), name the repo
`<username>.github.io`.

## License

[MIT](LICENSE)
