# PRL Esports

https://fp-league.github.io/PRL-Esports/

The same league engine as the Pinnacle Racing League site, pointed at this
repository and starting from an empty season.

## Pages
Home · Standings · Transfers · News · Teams · Drivers · Calendar · Results · Admin (passcode)

## Files
- `index.html` – page shell and navigation
- `style.css` – all styling
- `app.js` – pages, standings engine, admin panel
- `data.json` – **all league data**. Updated automatically by the Admin page.
- `assets/logo.png` – replace to change the badge

## Updating the site
Open the site → 🔒 Admin → passcode. The first time on each device, paste a GitHub
fine-grained token (owner **fp-league**, repo **PRL-Esports**, *Contents: Read and write*).
It must be a different token from the league site's — each one is scoped to its own repo.

## Hosting (GitHub Pages)
Repo → Settings → Pages → Source: *Deploy from a branch* → `main` / root → Save.

## Why the keys are renamed
This site and the Pinnacle Racing League site are both served from
`fp-league.github.io`, so they share one localStorage and one Cache Storage.
Everything that would have collided is namespaced here — `prle_gh_token`,
`prle_gh_key_enc`, `prle_gate`, `prle_tier`, and the service worker cache
`prl-esports-v1`. Leave those names alone unless you rename them on both sites.
