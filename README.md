# ilkaiser.github.io

Personal academic site of Marco Calamo, built with Jekyll and served by GitHub Pages.

## Updating content

Everything on the site comes from the YAML files in `_data/`. Edit them and push; GitHub Pages rebuilds in about a minute.

| To change | Edit |
|---|---|
| Name, email, profile links, photo | `_data/profile.yml` |
| Papers | `_data/publications.yml` (copy an entry; `type` is journal, conference, workshop or chapter) |
| News on the home page | `_data/news.yml` |
| Projects / open-source code | `_data/projects.yml`, `_data/code.yml` |
| Positions, education, talks | `_data/experience.yml` |
| Courses | `_data/teaching.yml` |
| About text | `index.html` |

To add a photo, save it as `assets/img/profile.jpg` (portrait, about 5:6) and set `photo: /assets/img/profile.jpg` in `_data/profile.yml`.

## Local preview

The system Ruby on macOS is too old, so preview runs in Docker:

```bash
docker run --rm -it -v "$PWD":/site -w /site -p 4000:4000 \
  -e BUNDLE_PATH=/site/vendor/bundle ruby:3.3 \
  bash -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

Then open http://localhost:4000.

## Palette

Travertine `#F1F3F2`, Ink `#18212E`, Amaranth `#822433`, Blueprint `#2C5A8C`, Graphite `#5B6470`, Rule `#CDD3D6`. Defined once in `assets/css/main.css`.
