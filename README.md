# Roger Raventós — Portfolio

Multilingual personal portfolio built with Astro and Tailwind CSS.

## Stack
- Astro 5
- TypeScript
- Tailwind CSS 4
- GitHub Actions
- GitHub Pages

## Local development
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
```

## Languages
- Catalan: `/ca/` (default)
- Spanish: `/es/`
- English: `/en/`

## Deployment
The workflow in `.github/workflows/deploy.yml` builds the static site and deploys it to GitHub Pages on every push to `main`.

In the repository settings, configure **Settings → Pages → Build and deployment → Source → GitHub Actions**.
