# Personal site

Single-file static site (`index.html`, no build step, no external dependencies) for GitHub Pages.

## Preview locally

```bash
python3 -m http.server 4173
```

Then open http://localhost:4173.

## Deploy to GitHub Pages

Create a public repository named `<username>.github.io`, push this folder to its `main` branch, and the site is served at `https://<username>.github.io`.

## Editing

- Chart data for the evolution curve is the `practice` / `heldout` / `rejected` values at the top of the `<script>` block.
- Bar chart values are inline `width` percentages next to their labels.
- Colours are CSS variables at the top of `<style>`, with a separate dark-mode set.
