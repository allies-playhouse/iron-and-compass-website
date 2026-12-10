# Iron & Compass

The public website for Iron & Compass, a Christ-centered community focused on
mentoring, leadership, stewardship, and service.

## GitHub Pages

This is a static site: `index.html`, `styles.css`, and the `assets/` directory
are served directly from the `main` branch. No build step or dependencies are
required.

To publish it, open **Settings → Pages** in the repository and select **Deploy
from a branch**, then choose `main` and the `/ (root)` folder. The site will be
available at `https://allies-playhouse.github.io/iron-and-compass-website/`.

## Local preview

Open `index.html` in a browser, or run a local static server from the repository
root, for example:

```sh
python3 -m http.server 8000
```

The supplied organization logo is in `assets/iron-compass-logo.png`.
