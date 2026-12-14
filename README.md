# Olympiafloppen

Nettsiden til Olympiafloppen (olympiafloppen.no), bygget med [Astro](https://astro.build) og hostet på Vercel.

## Kom i gang

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # bygger til dist/
```

## Struktur

- `src/pages/` – sidene (forside, nyheter, kolleksjon, aktiviteter, galleri, team)
- `src/content/nyheter/` – nyhetssaker som Markdown. Ny sak = ny `.md`-fil med samme felter som de andre.
- `src/assets/photos/` – bilder. Alt her vises automatisk i galleriet, og Astro lager optimaliserte versjoner ved bygg.
- `src/components/` – header, footer m.m.
- `src/data/kolleksjon.ts` – plaggene i kolleksjonen
- `public/brand/` – logoen i flere varianter (farger, mørk bakgrunn, symbol)
- `src/assets/brand/` – mønster og bannere
- `brand-source/` – originalfiler fra den grafiske profilen (ikke publisert)
- `src/styles/global.css` – farger og fonter fra den grafiske profilen (Orbitron + Source Sans 3).

## Deploy

Vercel bygger automatisk fra `main`. Hver pull request får en egen forhåndsvisning.
