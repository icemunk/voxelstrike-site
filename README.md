# The VoxelStrike website

This is a static site: plain HTML, CSS and JavaScript modules that read two generated JSON files. There is no
framework and no build step for the page itself. The files you edit and the files a tool writes are kept apart,
so regenerating the data never overwrites an edit.

## What is what

| File | What it is | Who changes it |
|---|---|---|
| `index.html` | The page: header, trailer block, nav, every section's heading and copy, the card `<template>` | you |
| `style.css` | All styling | you |
| `site.json` | Settings: the trailer's YouTube id / link, `hide_sections` (section ids to leave out) | you |
| `js/main.js` | Start-up: loads `site.json` and the data, fills every `data-render` container, and connects the features | you, rarely |
| `js/sections.js` | One render function per list, looked up by the name a container asks for | you, to add or change a list |
| `js/ui.js` | The pieces every list is built from: `card`, `table`, `figure`, `h`, and number formatting | you, rarely |
| `js/trailer.js`, `js/filter.js`, `js/lightbox.js` | One feature each | you, rarely |
| `data/game.json` | **Generated** from the game's tables by `sitedata.py` (`python sitegen.py --data`) | tools only |
| `data/trailer.json` | **Generated** by `python trailer.py --site` | tools only |
| `media/` | **Generated** renders (`python sitegen.py`, `python trailer.py --site`) | tools only |
| `manifest.json` | The build's own bookkeeping (source hashes, facts) | tools only |

## Common edits

- **Change text**: edit it in `index.html`.
- **Change the look**: `style.css`. The card markup is the `<template id="t-card">` at the bottom of `index.html`.
- **Swap the trailer video**: put the YouTube id in `site.json` (`trailer.youtube`, `trailer.youtube_url`).
- **Hide a section**: add its id to `hide_sections` in `site.json` (e.g. `["campaign"]`).
- **Add a list**: put `<div data-render="my-list"></div>` in `index.html`, and add `"my-list": (el, data) => ...` to
  `sections` in `js/sections.js`. If it needs new facts from the game, add them in `sitedata.py`.
- **Change what a card says** (a stat, a tag): `sitedata.py`, then `python sitegen.py --data`.

## Preview

    python -m http.server 8842 --directory site

Then open http://localhost:8842 in a browser. The page needs a server because it uses JavaScript modules,
which browsers do not load from `file://`.

## Before publishing

    python site_check.py          # the gate: every referenced file exists, every module import resolves, sizes fit
    python publish_site.py        # reports where things stand; add --mirror --yes to publish to GitHub Pages
