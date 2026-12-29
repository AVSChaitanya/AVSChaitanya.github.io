# Chaitanya Identity Project

An independent identity product in development, built on Keycloak. This repository contains the public project website and its documentation. The product name and feature set are still being defined, so the site describes the project without promising capabilities that are not yet available.

## Project status

The product is in early development. Follow the [public repository](https://github.com/AVSChaitanya/AVSChaitanya.github.io) for updates. This is an independent project and is not affiliated with or endorsed by the Keycloak project.

## Website

The website is published at [https://avschaitanya.github.io/](https://avschaitanya.github.io/).

### Publish changes

GitHub Pages deploys the root of the `main` branch. Push changes to `main` and check **Settings → Pages** for deployment status.

The site uses HTML and CSS with no framework, package installation, or build step.

### Preview locally

From the repository root, run `python -m http.server 8000`, then open `http://localhost:8000`.

## Repository structure

```text
.
├── assets/
│   ├── css/site.css
│   └── identity-mark.svg
├── index.html
└── README.md
```

## Content notes

- Only describe capabilities that have been implemented and verified.
- Keep the independent-project and Keycloak attribution clear.
- Update the title and social metadata in `index.html` when the product has a public name.
- Keep layout and responsive styles in `assets/css/site.css`.