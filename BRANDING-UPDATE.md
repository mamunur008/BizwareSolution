# Bizware Solutions — logo and color update

The website's previous purple letter-B logo has been replaced with the stacked-layers official logo shown in the reference image. The main visual system is now navy and blue.

Core colors:
- Navy background: `#06182B`
- Logo navy: `#092B4A`
- Royal blue: `#2563EB`
- Light blue: `#65AAFF`
- Slate grey: `#526B82`

Files modified: `src/App.vue`, `src/style.css`, `public/assets/favicon.svg`.
New files: `public/assets/bizware-mark.svg`, `public/assets/bizware-mark-inverse.svg`.

## Update GitHub
Copy this package's extracted files into your existing `BizwareSolution` repository. Preserve the `.git` directory.

```sh
npm install
npm run build
git add -A
git commit -m "Apply official Bizware logo and navy-blue branding"
git push origin main
```

Netlify: `npm run build`, publish `dist`.

The header, footer, and hero use transparent marks extracted directly from the uploaded official logo image:
- `/assets/bizware-logo-light.png`: navy/blue on light backgrounds.
- `/assets/bizware-logo-dark.png`: white/azure on dark backgrounds.
