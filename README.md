# Lincoln Cent Collection (1909–2014)

An interactive, static web catalog for examining a nine-page Lincoln cent album. The project demonstrates a browser-based image catalog, year-by-year navigation, and close-up inspection of photographed collectibles.

**Live catalog:** https://nightripperr.github.io/lincoln-cents/collection/

## Features

- Browse the album and individual Lincoln cent issues by date.
- Inspect photographed obverse and reverse sides, with enlargement and detail views where supplied.
- Responsive HTML, CSS, and JavaScript interface, with keyboard-focus styling and locally hosted images.
- Static deployment through GitHub Pages; no backend or build command is required.

## Repository structure

| Path | Purpose |
| --- | --- |
| `collection/index.html` | Main album browsing and inspection experience |
| `index.html` | Entry point and alternate coin inspection interface |
| `catalog/` | Album page and catalog photographs |
| `row-*.js` | Data modules for photographed album slots |
| `cent-*.webp` | Individual coin imagery |

## Run locally

With Python 3 installed, run this command from the repository root:

```sh
python3 -m http.server 8000
```

Visit `http://localhost:8000/collection/` in a browser. Serve the site over HTTP so relative asset URLs behave as they do on GitHub Pages.

## Maintenance

When changing the catalog, check the date and mintmark labels against the photographed item, verify front and back pairings, and test the detail views on both desktop and mobile. Do not treat an image or descriptive label as an independent coin grading or authentication result.

## Maintainer

Brandon Hyland / Nightripper Studios — [GitHub profile](https://github.com/Nightripperr).

This repository is publicly viewable. Public visibility does not itself grant reuse rights to source code, photographs, fonts, or other assets. No open-source license is declared by this README.
