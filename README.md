# Personal website

Static single-page site for GitHub Pages. No build step — just edit `index.html`.

- `index.html` — the whole site (HTML + CSS in one file)
- `cv.pdf` — downloadable CV, linked from the header
- `profile.jpg` — profile photo shown in the header

## Preview locally

    open index.html

## Publish

    git add -A && git commit -m "Update site" && git push

## Regenerating cv.pdf

`cv.html` is the source. It deliberately uses system fonts (Palatino / Helvetica Neue)
instead of Google web fonts: Chrome renders variable fonts to PDF with a scrambled
text layer, which breaks copy-paste, Ctrl+F and CV parsers.

After editing it:

    "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
      --headless --disable-gpu --virtual-time-budget=6000 \
      --no-pdf-header-footer --print-to-pdf=cv.pdf \
      "file://$PWD/cv.html"
