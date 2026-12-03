# talk-stylish

Slides for a talk on [stylish](https://github.com/KrisanatA/stylish), which
attaches spreadsheet-style cell formatting and notes to any R vector.

## Render

The slides are a Quarto revealjs deck. Rendering runs the R code, so it needs
stylish, dplyr, tibble and fansi installed:

```r
# install.packages("pak")
pak::pak(c("KrisanatA/stylish", "dplyr", "tibble", "fansi"))
```

```sh
quarto preview   # live preview
quarto render    # builds _site/index.html
```

## Deploy

Publish to the `gh-pages` branch (renders locally, then pushes the site):

```sh
quarto publish gh-pages
```

Then set GitHub Pages to serve from the `gh-pages` branch.
