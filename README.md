# The Loom That Read Cards

In 1804 a silk loom started taking instructions from punched holes. Punch your own cards and watch the cloth appear.

**Live site:** https://vadym-rogynskyi.github.io/jacquard-cards/

![Screenshot of The Loom That Read Cards](cover.jpg)

## What it does

- Card puncher wired to a working loom
- Moving hooks and needles for every row
- Ready patterns and random ones
- Save your weave as an image
- The path from silk to software, without the shortcuts

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
