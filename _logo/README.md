# Lab logo source

`oakes-lab-logo.svg` is the editable Inkscape source for the Oakes Lab logo. Jekyll skips folders that start with an underscore, so nothing here is published. Web exports go in `assets/img/`.

- **Canvas:** 2400×1600 px (3:2), trimmed to the flag. The `viewBox` starts at `80 112` because the drawing was made on a larger page. Path points are whole numbers to keep the file small.
- **Layers:** `colours` (four 400 px bands and their arrow tips), `trunk`, `Branches` (tree, hill and the "OAKES" text). The tree layers are shifted left 167 px so the tree is centred on the flag.
- **Colours:** Polytechnique's 2025 red `#ED1C24`, green `#25B34B` and blue `#00BDF2`. The orange is `#F57821`, halfway between Poly's `#F15A22` and the older, yellower `#F9961F`.
- **Font:** "OAKES" is live text in Bebas Neue, 444 px. The font and its licence (SIL Open Font License) are in `fonts/`; install it, or point fontconfig at that folder, before opening the source in Inkscape.

## Web exports

Export with the text converted to paths, since browsers don't have the font:

```bash
inkscape _logo/oakes-lab-logo.svg --export-text-to-path --export-plain-svg --export-filename=assets/img/oakes-lab-logo.svg
inkscape assets/img/oakes-lab-logo.svg --export-width=1200 --export-filename=assets/img/oakes-lab-logo.png
```

The committed web SVG was also rounded to whole numbers and stripped of unused attributes, which brings it to about 70 KB.

The original oak photo used for tracing, and older versions of the logo, are kept outside this repo in the Poly `lab_logo` folder.
