🇬🇧 English | [🇬🇪 ქართული](README.ka.md)

# GTU GIS: course materials website

Source of **[gtu.qgis.ge](https://gtu.qgis.ge/)**, the Geographic Information Systems (GIS) course materials of the **Georgian Technical University (GTU)**. The site is bilingual: Georgian at the root and English under [`/en/`](https://gtu.qgis.ge/en/).

## What is here

- **ICS - GIS**: the English-taught *GIS Fundamentals* course of the Faculty of Informatics and Control Systems (syllabus, schedule, theory, ArcGIS Pro labs, presentations, exams).
- **Spatial algorithms**: Quadtree, spatial indexes, tiles, TIN/Voronoi, interpolation, clustering, graphs and more, with interactive demos and Python code (Georgian and English).
- **Quizzes**: a bilingual self-study quiz (progress is stored only in your browser).
- **Android app and PWA**: the site is installable as a PWA, and an Android WebView app lives in [`app/`](app/).

> The **GIS SKA** and **GISC - SD** materials are no longer part of this site. GIS SKA now lives in the open documentation at [osdoc.qgis.ge](https://osdoc.qgis.ge/GIS_SKA/); GISC - SD has been retired.

## Repository layout

| Path | Content |
|---|---|
| `docs/` | Markdown sources. `page.md` is Georgian, `page.en.md` is the English version |
| `docs/ICS_GIS/` | ICS - GIS course, including `Spatial_algorithms/` |
| `docs/Quiz/` | Quiz page and question data |
| `overrides/` | Material theme overrides |
| `mkdocs.yml` | Site config, navigation and the i18n plugin |
| `app/` | Flutter Android app |

## Languages

Translations use [`mkdocs-static-i18n`](https://github.com/ultrabug/mkdocs-static-i18n) with the *suffix* structure. To translate a page, add `name.en.md` next to `name.md`. Pages without an English file show the Georgian text under `/en/`. Navigation labels are translated in `mkdocs.yml` under `nav_translations`.

## Run locally

```bash
pip install -r requirements.txt
mkdocs serve
```

`mkdocs build --strict` runs in CI on every push and pull request; `main` is published to GitHub Pages.

## Contributing

Open a pull request against `main`. Keep Georgian and English versions of a page in sync where both exist.

## Contact

- **Email**: [giorgi.kapanadze@gtu.ge](mailto:giorgi.kapanadze@gtu.ge)
- **Phone**: +995 579320618
- **Site**: [gtu.qgis.ge](https://gtu.qgis.ge/)
