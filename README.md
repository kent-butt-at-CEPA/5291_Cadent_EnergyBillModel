# Illustrative UK Energy Bill Dashboard

This folder now contains both:

- a lightweight Python preview app
- a GitHub Pages-ready static site in `docs/`

The static site is the preferred version for client sharing.

The app uses fake data and includes:

- archetype selection
- region selection
- a forecast-year slider
- a linked annual bill line chart
- a stacked annual bill bar chart
- a monthly bill heatmap by region

## Static site for GitHub Pages

The publishable site lives in `docs/` and includes:

- `docs/index.html`
- `docs/styles.css`
- `docs/app.js`
- `docs/dashboard-data.json`
- `docs/assets/cepa-logo.png`

To publish on GitHub Pages, push this folder to a GitHub repository and configure Pages to deploy from the `main` branch using the `/docs` folder.

## Preview locally

To preview the static site locally:

```powershell
python -m http.server 8000 -d docs
```

Then open [http://127.0.0.1:8000](http://127.0.0.1:8000).

## Legacy Python preview app

From this folder:

```powershell
python app.py
```

Then open [http://127.0.0.1:8000](http://127.0.0.1:8000) in a browser.

To use a different port:

```powershell
python app.py --port 8050
```

## Notes

- The values are synthetic and for visualisation/demo purposes only.
- The static site is the version intended for GitHub Pages.
- The Python app is intentionally dependency-light and remains available as a local preview option.
- If you want, this can still be refactored later into Dash, Streamlit, or Shiny for Python once the target runtime is fixed.
