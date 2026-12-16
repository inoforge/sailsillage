# Sail Sillage

Sail Sillage is a responsive yacht charter concept. It lets visitors explore a vessel and browse a charter experience before reaching an inquiry form demonstration.

The [interactive showcase](https://inoforge.github.io/sailsillage/) contains an original 3D vessel with orbit controls and feature hotspots. The [charter page](https://inoforge.github.io/sailsillage/charter/) includes a scroll-linked video, yacht imagery, responsive navigation, and a front-end inquiry form.

## Project layout

| Path | Purpose |
| --- | --- |
| `docs/index.html` | Project showcase |
| `docs/charter/` | Charter page, local images, video, and interaction scripts |
| `.github/workflows/deploy-pages.yml` | Publish `docs/` to GitHub Pages |

## Run locally

Install Python 3 and serve `docs/` from the repository root.

```sh
python3 -m http.server 8000 --directory docs
```

Open `http://localhost:8000/` for the showcase or `http://localhost:8000/charter/` for the original page. The form demonstrates the interface and does not send submissions. See [media credits](NOTICE.md) and [LICENSE](LICENSE).
