# praneetp.dev

Personal site for Praneet Popuri, built with [Astro](https://astro.build) and Tailwind CSS. Deployed on [Vercel](https://vercel.com).

## Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`              | Installs dependencies                            |
| `npm run dev`               | Starts local dev server at `localhost:4321`      |
| `npm run build`             | Build the production site to `./dist/`           |
| `npm run preview`           | Preview the build locally, before deploying      |
| `npm run astro ...`         | Run CLI commands like `astro add`, `astro check` |

## Project structure

```text
/
├── public/            static assets served as-is (favicon, images, robots.txt, resume)
├── src/
│   ├── components/    shared Astro components (BaseHead, Header, Footer, ...)
│   ├── content/       blog post content collection
│   ├── layouts/       page layouts (BaseLayout, PostLayout)
│   ├── pages/          route files
│   └── styles/         global CSS / Tailwind entry
└── astro.config.mjs
```
