# Muzej Životinjskih Crteža

Dječja web igra bojanja životinja u hrvatskom jeziku. Igrač boja SVG crtežine životinja, zarađuje novčiće, izlaže ih u muzeju i otključava nove palete.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — API server (port 8080)
- Muzej igra: `artifacts/muzej: web` workflow (port 18432, preview `/`)

## Stack

- pnpm workspace, Node.js 24, TypeScript 5.9
- Muzej igra: čisti vanilla HTML/CSS/JS u jednoj datoteci (`artifacts/muzej/index.html`)
- API: Express 5, DB: PostgreSQL + Drizzle ORM

## Where things live

- `artifacts/muzej/index.html` — **kompletna igra** (sve u jednoj datoteci: HTML+CSS+JS+SVG)
- `artifacts/api-server/src/` — Express API server (za buduće backend funkcionalnosti)

## Architecture decisions

- Igra je implementirana kao čisti vanilla JS u `index.html` bez React frameworka
- SVG životinje generirane su programatski u JS-u i renderiraju se na `<canvas>` element
- Flood-fill algoritam koristi Int32Array stack i Uint8Array visited za performanse
- Svo stanje igre sprema se u `localStorage` (`muzej_v2` + `muzej_gallery`)
- Galerija (imageData) sprema se odvojeno od ostatka stanja radi veličine podataka

## Product

- **Naslovnica**: džungla s animiranim listovima, bljeskajućim očima, SVG ilustracijom
- **Bojanje**: 12 detaljnih SVG životinja + 88 generičkih; flood-fill + kist alat; poništi akcije
- **Ekonomija**: 10 novčića po izloženom crtežu; kupovina novih životinja (100 ukupno)
- **Muzej**: galerija sa zlatnim okvirima, reflektorom, brojačem posjetitelja
- **Palete**: 6 paleta (otključavaju se na 0/20/40/60/80/100 crteža); 8–64 boje + efekti
- **Zanimljivosti**: statički faktoid panel za svaku životinju
- **Web Audio API**: zvukovi novčića, kista, otključavanja

## User preferences

- Jezik: hrvatski (hr)
- Čisti HTML/CSS/JS bez frameworka — sve u jednoj HTML datoteci
- Tematika: džungla, životinji, boje, muzej

## Gotchas

- SVG se renderira na canvas via Blob URL — ovo može biti sporo na mobitelu
- localStorage ima limit ~5MB; za veliki broj slika galerija može biti puna
- `canvas.toDataURL('image/png')` sprema full-res sliku — za 100+ crteža može biti problematično

## Pointers

- Vidi `pnpm-workspace` skill za strukturu monorepa
