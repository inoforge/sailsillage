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

- `dist/index.html` — page markup, styles, and interaction logic.
- `dist/hero.png` and `dist/yacht.png` — generated imagery used by the site.

## Notes

- The animated sequence is a seven-second preview hosted by MotionSites. It requires an internet connection and may stop working if the original host removes it. It is a video rather than an interactive 3D model; review permissions before reusing or redistributing third-party assets.
- The inquiry form is a front-end demonstration. It does not submit or save information.
- Google Fonts requires an internet connection; system fonts are used as a fallback.
