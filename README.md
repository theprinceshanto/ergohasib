# hasib — personal site

Astro 5 static site, built from `../site/sitemap-and-nav.html`. Hasib design system (Jost, ink, paper, vermilion).

## Run

```bash
npm install
npm run dev      # http://localhost:4321, drafts visible and marked
npm run build    # type-check + static build to dist/ (drafts excluded)
npm run preview  # serve dist/
```

## Fill in before launch

`src/data/site.ts`: email, GitHub, LinkedIn, Facebook, Aelnir URL, CV PDF. Anything left `null` is hidden; `npm run dev` lists what is missing in the footer.
`src/data/cv.ts`: dates, employer, results.
`astro.config.mjs`: `site` (your domain), and `base` if hosting at `user.github.io/repo`.

## Add content

Copy the `_template.md` in each folder (files starting with `_` are never published):

- `src/content/work/` — ML projects. `featured: true` puts one on Home (max three).
- `src/content/writing/` — posts. `type: note`, `log` or `essay`; `series: existential-debugging` or `accidental-entrepreneur` (names and taglines live in `src/data/site.ts`); `lang: bn` for Bengali. `draft: true` keeps it off the built site.
- `src/content/products/` — Aelnir apps. The Products page shows an empty state until the first file exists.

The two posts in `writing/` are drafts written from the brand plan; rewrite them in your own words before removing `draft: true`.

## Analytics (Google Tag Manager)

Container `GTM-KL43ZTQB`, set as `gtmId` in `src/data/site.ts`. `src/components/Analytics.astro` is rendered by `src/layouts/Base.astro`, so every page that uses the base layout (all of them, and any new one) gets it automatically. It only loads in the built site, never in `npm run dev`.

`npm run build` ends with `scripts/check-gtm.mjs`, which fails the build (and so the deploy) if any page is missing the tag. Set `gtmId` to `null` to turn analytics off everywhere.
