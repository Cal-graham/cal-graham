# Calum Graham — Portfolio

Personal portfolio site, live at **https://cal-graham.github.io/cal-graham/**.

The site is a single page, [`index.html`](index.html): HTML, CSS and plain JavaScript (WebGL for the star-trail hero), built and served with Vite. Its photos and line drawings live in [`public/`](public/) and [`public/img/`](public/img/). The earlier React version's source (`App.tsx`, `components/`, `constants.ts`) is still in the repo but is no longer used by the build.

## Run locally

Prerequisite: Node.js 20+

```sh
npm install
npm run dev
```

Then open http://localhost:3000/cal-graham/.

## Editing content

All text lives in [`index.html`](index.html). The project list for the star chart is the `PROJ` array in its script, and project images go in [`public/img/`](public/img/).

## Deploying

Pushing to `main` runs [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which builds the site and publishes `dist/` to the `gh-pages` branch.

To check a production build locally:

```sh
npm run build
npm run preview
```
