# Craft & Batched

The website for [@craftandbatched](https://www.instagram.com/craftandbatched/): riffs on the classics and new recipes, each written for one glass or a bottle for the party.

Live site: https://kinkophs-sketch.github.io/craft-batched/

## How it updates

- `index.html` is the whole site. `hero.jpg` is the brand photo on the home page and never changes.
- Every Sunday the **Weekly Batched Cocktail** scheduled task creates a new pour, adds it to the site's `weekly-data` block, publishes the Claude artifact, then commits the same `index.html` here. GitHub Pages serves it from `main`.
- Don't hand-edit the `weekly-data` block; the weekly task owns it.

For adults of legal drinking age. Please enjoy responsibly.
