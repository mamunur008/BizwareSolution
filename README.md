# Bizware Solutions — Vue 3 corporate website

Built with Vue 3, Vite, the original Bizware navy/purple visual design and team photographs provided by the user.

## Local development

```bash
npm ci
npm run dev
```

## Production

```bash
npm run build
```

Upload `dist/` to Netlify for manual deployments, **or** connect the repository to Netlify with:

- Base directory: repository root (empty)
- Build command: `npm run build`
- Publish directory: `dist`
- Node.js: 22

The included `netlify.toml` handles the build. Do **not** use the old static-site publish directory `.` for this Vue version.

## Content and images

- Team biographies, categories, links, skills: `src/team.json`
- Team section markup: `src/App.vue`
- Site styling: `src/style.css`
- Staff photos: `public/assets/team/*.webp`
- Other artwork: `public/assets/`

Job titles come from the supplied ID card images. The longer profiles for Mamun, Fahmina, Mahmudul, Adnan and Tarikul are based on the supplied CVs. Brief descriptions for other people are conservative and should be approved before public release. Historic employer/client names, private contact information, blood group and identification numbers are excluded.

## Contact form

The visible form submits to the Netlify Forms endpoint. A separate, hidden form definition in `index.html` allows Netlify to detect the fields when building the Vue app. In Netlify > Forms enable form detection and redeploy. In Forms > Submission notifications add the intended email recipient your chosen authorized notification address (Netlify may require that person to be an active Netlify team member). Test form submissions on the deployed site. Notification email is configured in the Netlify UI, not through frontend JavaScript.

This project does not claim to have deployed to your GitHub or Netlify account.
