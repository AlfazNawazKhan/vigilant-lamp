# Alfaz Nawaz Khan Shrabon: Data Analyst Portfolio

A one-page portfolio with a warm studio-style hero, skill charts, selected projects and contact links.

## Features

- Full-width hero with a cut-out, warm-lit portrait
- Bar chart of tools and radar chart of analysis skills
- Short project list with generous blank space
- Responsive layout for desktop and mobile

## Built with

| Part | Technology |
|---|---|
| Structure | HTML5 |
| Styling | Inline CSS, plus one `<style>` block for colors, hover, focus and media queries |
| Framework | Vue 3.5.13 (global build, render functions) |
| Charts | Chart.js 4.4.1 |
| Font | Inter Tight (Google Fonts) |

There is no build step and nothing to install.

## Run locally

Open `shrabon-portfolio.html` in a browser. An internet connection is needed to load Vue, Chart.js and the font.

To serve it instead:

```bash
python -m http.server 8000   # run inside the project folder
```

Then visit `http://localhost:8000/shrabon-portfolio.html`.

## Customize

All edits are made in `shrabon-portfolio.html`.

| To change | Edit |
|---|---|
| Tool skill levels | `const tools` |
| Analysis skill levels | `const craft` |
| Project list | `const work` |
| Project count (13+) | The `'13+'` text in the script |
| Headline | The `<h1>` element |
| Accent and text colors | The `:root` variables (some colors are also written directly in the markup and script) |
| Photo | The `src` of the `<img class="photo">` element |

The photo is embedded as a base64 data URI. To replace it, use a transparent PNG or WebP and point `src` to its path.

Skill levels are placeholder estimates out of 100. Update them to your own ratings before sharing.

## Deploy on Vercel

1. Rename `shrabon-portfolio.html` to `index.html`.
2. Push it with this README to a GitHub repository.
3. In Vercel, import the repository and choose the "Other" framework preset.
4. Leave the build command empty and deploy.

## Contact

- Email: alfaz.nawaz.khan@outlook.com
- LinkedIn: [lord-alfaz-black](https://linkedin.com/in/lord-alfaz-black)
- GitHub: [alfaznawazkhan](https://github.com/alfaznawazkhan)
