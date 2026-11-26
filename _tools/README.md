# Orthodox Calendar website generator

Everything public on the site except `get/`, `saint/`, `privacy-policy.html` and `support.html`
is written by `build.py`. This folder starts with an underscore so GitHub Pages does not publish it.

## Rebuild

    python3 _tools/build.py

Run it after every change to `saint/saints/*.json` (new saints, new names), to a guide in
`_tools/guides/`, or to the page templates in `build.py`. It deletes and rewrites
`calendar/`, `name-days/`, `saints/`, `guides/`, `today/`, `assets/days/`, plus `index.html`,
`404.html`, `sitemap.xml` and `assets/names.json`. Then commit and push to publish.

`_tools/lastmod.json` records a hash and a date for every page. A page's sitemap `<lastmod>` and
`dateModified` only move when its HTML actually changes, so commit this file with every rebuild.

Rebuild once in January as well: the fasting guide's dates table and title cover the build
year and the two after it (`FAST_YEARS`), and the footer shows the year.

## Saint icons

    python3 _tools/prep_icons.py

Converts the app's public-domain saint icons (iOS asset catalog) to WebP and writes
`_tools/icons.json`. Run it when icons are added to the app, then run `build.py`.

## Domain

The site lives at https://orthodoxcalendar.net (`ORIGIN` and `PREFIX` at the top of `build.py`,
and the `CNAME` file). The old `dtragas.github.io/orthodox-calendar/` addresses redirect there.
`.well-known/` holds the files that let shared links open the iOS and Android apps.

## Hand-written files

`assets/site.css`, `assets/site.js`, `_tools/guides/*.html` (guide text), `_tools/og.html`
(source of `assets/img/og.png`, the link-preview image).

## Adding name-day names (both apps + this site)

Edit the table in `_tools/names_table.py` (key `"M-D-Saint name"`, masculine and feminine lists), then:

    python3 _tools/apply_names.py          # dry run, shows what would change
    python3 _tools/apply_names.py --write  # edits iOS Swift, Android Kotlin and saint/saints/*.json
    python3 _tools/build.py

It refuses to write if the three copies of a saint's name lists are out of sync.

`build.py` also writes `assets/app-names.json`, which the apps (1.0.24 and later) download about
once a day (`RemoteNames.swift` / `RemoteNames.kt`). So a new spelling for an EXISTING saint goes
live in the apps a day or so after you push the rebuilt site, with no app update. The apps only
add names from that file, never remove them. New saints still need an app update, and so does
any name you want in the apps' built-in lists (run `apply_names.py --write` as above).

`build.py` also writes `assets/app-icons.json` (saint → icon file + the start of its MD5), which
the apps (1.0.25 and later) check about once a day (`RemoteIcons.swift` / `RemoteIcons.kt`). Each
app ships a copy of that file taken at release time and downloads only the pictures that differ
from its copy. So a new or replaced icon goes live in the apps a day or so after you push: add the
picture to the iOS and Android trees as usual, run `prep_icons.py` (then check the Demetrios `src`
in `icons.json` is still a URL), run `build.py`, push. At each app release, copy the current
`assets/app-icons.json` to `OrthodoxCalendar/Services/bundled-icons.json` (iOS) and
`app/src/main/res/raw/bundled_icons.json` (Android).
