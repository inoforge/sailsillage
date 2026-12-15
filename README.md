# Sail Sillage by Innocent Leonce

Sail Sillage is a responsive cinematic yacht charter concept by Innocent Leonce inspired by the MotionSites Yacht Charter design. The website includes a scroll-controlled video preview, mobile navigation, yacht imagery, and a demonstration inquiry form.

**Live site (automatically deployed):** https://inoforge.github.io/sailsillage/

**Earlier ChatGPT Site:** https://wake-yacht-charter-8437.the-coolking.chatgpt.site

## Run locally

No dependencies or build step are required. From the project directory run:

```sh
python -m http.server 8000 --directory dist
```

Open http://localhost:8000 in a browser. You can also deploy the contents of `dist/` to a static hosting service.

## Project files

- `.openai/hosting.json` — the existing ChatGPT Site's hosting identity and static deployment directory.
- `dist/index.html` — page markup, styles, and interaction logic.
- `dist/hero.png` and `dist/yacht.png` — generated imagery used by the site.
- `dist/yacht-charter-preview.mp4` — the seven-second MotionSites preview used for the animated sequence.

## Deployment and synchronization

The `dist/` directory contains the complete static website; there is no separate framework source or build process. Changes to `dist/` pushed to the `main` branch automatically deploy to GitHub Pages using `.github/workflows/deploy-pages.yml`. The earlier ChatGPT Site is a separate deployment: it does not update automatically when GitHub changes, and changes made in Sites do not automatically update GitHub.

## Notes

- The animated sequence is a local copy of a seven-second MotionSites preview, rather than an interactive 3D model. The preview is third-party content; review permissions before using or redistributing it.
- The inquiry form is a front-end demonstration. It does not submit or save information.
- Google Fonts requires an internet connection; system fonts are used as a fallback.
