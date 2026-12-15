# WAKE — Yacht Charter

A responsive cinematic yacht charter concept inspired by the MotionSites Yacht Charter design. The website includes a scroll-controlled video preview, mobile navigation, yacht imagery, and a demonstration inquiry form.

**Live site:** https://wake-yacht-charter-8437.the-coolking.chatgpt.site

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

The `dist/` directory contains the complete static website; there is no separate framework source or build process. The hosting configuration points to the existing ChatGPT Site. This GitHub repository is a copy of the project, not an automatic sync: changes to the GitHub repository do not automatically update the live site, and changes in Sites do not automatically update GitHub.

## Notes

- The animated sequence is a local copy of a seven-second MotionSites preview, rather than an interactive 3D model. The preview is third-party content; review permissions before using or redistributing it.
- The inquiry form is a front-end demonstration. It does not submit or save information.
- Google Fonts requires an internet connection; system fonts are used as a fallback.
