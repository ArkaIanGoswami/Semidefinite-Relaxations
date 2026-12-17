# Semidefinite relaxations

Notes on semidefinite relaxations of quadratic and bilinear problems over ±1 vectors: max-cut and the Goemans–Williamson algorithm, Grothendieck's inequality and Krivine's rounding, with an interactive animation. Built with [Quarto](https://quarto.org).

```
_quarto.yml                      site configuration
index.qmd                        home page
max-cut.qmd                      max-cut and the Goemans–Williamson algorithm
grothendieck.qmd                 Grothendieck's inequality
figures/                         figures (SVG)
animations/grothendieck-sdp.html interactive animation (self-contained)
styles.css                       style additions
docs/                            the rendered website, served by GitHub Pages
```

## Publish

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, then branch `main` and folder `/docs`.

## Edit

Edit the `.qmd` files and run `quarto render`, which rewrites `docs/`. Run `quarto preview` to see changes while editing.
