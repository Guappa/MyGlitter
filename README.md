# MyGlitter — Guapo Theme for SABnzbd

A dark theme for SABnzbd's Glitter interface.

![Screenshot](screenshot.png)

## Compatibility

`main.tmpl` only works with the SABnzbd version it is made for:

- **5.2.0:** the files in this repo
- **5.1.x:** [this older `main.tmpl`](https://github.com/Guappa/MyGlitter/blob/544ef614490db190f8836729424b27ede4406b3f/main.tmpl), with the same `custom.css` and `dark-pattern.png`

## Installation

1. Inside your SABnzbd installation folder, create:
   ```
   interfaces/Glitter/templates/static/stylesheets/guapo/
   ```
   and copy `custom.css` and `dark-pattern.png` into it.

2. Copy `main.tmpl` to:
   ```
   interfaces/Glitter/templates/main.tmpl
   ```
   (overwrite the existing file)

3. Restart SABnzbd.

## Updating SABnzbd

`custom.css` and `dark-pattern.png` are in a `guapo/` subfolder SABnzbd doesn't touch, so they survive updates. Only `main.tmpl` gets overwritten. Before copying it back, check under Compatibility that it matches your new SABnzbd version. An older one can break the interface.
