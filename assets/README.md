# assets

```
assets/
├── banner/     hero.svg (profile banner), logo.svg
├── logos/      one 128x128 PNG logo per project, named by slug (e.g. gitzy.png)
├── projects/   project thumbnails and screenshots (one file per project, e.g. gitzy.webp)
└── _archive/   old banner backups (.bak), not used by the README
```

- Put the banner and logo in `banner/`, project logos shown in the README in `logos/`, project images in `projects/`, and anything retired in `_archive/`.
- Reference images from the root README with relative paths, e.g. `assets/banner/hero.svg`.

## Editing the text in hero.svg

1. Open `banner/hero.svg` in a text editor and search for the words you want to change.
2. Each line of text is its own `<text>` or `<tspan>` element. Edit the words between the tags.
3. Fonts are embedded as base64 inside the file, so do not edit the `@font-face` data. The embedded font only contains the glyphs it was exported with, so new characters may fall back to a default font.
4. Save, then reload the README preview.
