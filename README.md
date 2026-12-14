# Olympiafloppen

Nettsiden til Olympiafloppen (olympiafloppen.no), bygget med [Astro](https://astro.build) og hostet på Vercel.

## Kom i gang

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # bygger til dist/
```

## Struktur

- `src/pages/` – sidene (forside, nyheter, aktiviteter, galleri, team)
- `src/content/nyheter/` – nyhetssaker som Markdown. Ny sak = ny `.md`-fil med samme felter som de andre.
- `src/assets/photos/` – bilder. Alt her vises automatisk i galleriet, og Astro lager optimaliserte versjoner ved bygg.
- `src/components/` – header, footer, logo m.m.
- `src/styles/global.css` – farger, fonter og felles stil.

## Deploy

Vercel bygger automatisk fra `main`. Hver pull request får en egen forhåndsvisning.
