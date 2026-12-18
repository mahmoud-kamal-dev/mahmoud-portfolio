# Mahmoud Kamal, portfolio

Static site. No framework, no build step, no external requests (fonts and images are local).

```
index.html
styles.css
assets/img/      screenshots (webp)
assets/fonts/    self-hosted woff2: Instrument Serif, Instrument Sans, IBM Plex Mono
assets/favicon.svg
```

## Deploy

- **Vercel**: vercel.com/new, drag this folder in (or `vercel` in this folder). Framework preset: Other. No build command, output directory = root.
- **GitHub Pages**: push the folder to a repo, then Settings > Pages > Deploy from a branch > main / root.
- Any static host: upload the folder as it is.

## Editing

- Text lives in `index.html`.
- Colours, type and spacing are the variables at the top of `styles.css`.
- To swap a screenshot, replace the file in `assets/img/` keeping the same name, or change the `src` in `index.html`. Desktop shots look best at 1440px wide, phone shots at 390px wide.
