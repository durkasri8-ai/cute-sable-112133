# Guess the Number!

A small, self-contained browser game: pick a difficulty, guess the secret number, and try to beat your best score (saved in your browser's local storage).

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: markup, styles and script in one file |
| `netlify.toml` | Netlify settings: publish directory, security and caching headers |
| `.gitignore` | Files that should not be committed |

## Run locally

There is no build step. Open `index.html` in a browser, or serve the folder with any static server, for example:

```bash
npx serve .
```

Or with the Netlify CLI, which also applies the headers from `netlify.toml`:

```bash
netlify dev
```

## Deploy

The site is hosted on Netlify. Every push to the `main` branch publishes the root folder as configured in `netlify.toml`.
