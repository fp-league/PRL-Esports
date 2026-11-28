The PRL Esports organisation site.

https://fp-league.github.io/PRL-Esports/

One static page, no build step. Sibling sites:

- Pinnacle Racing League — https://fp-league.github.io/PRL/
- Hub — https://fp-league.github.io/PRL-HUB/

## Live figures

The season, tier count, driver count, constructor count and points ladder
are read at page load from the league's own `data.json`:

    https://raw.githubusercontent.com/fp-league/PRL/main/data.json

So signing a driver on the league site updates this page too, with nothing
to edit here. If that read fails the page still renders and says the live
figures are unavailable.

## The one thing to edit

Near the top of the `<script>` block:

    const DISCORD_INVITE = "";

Paste the server invite between the quotes and the Discord button on the
"Get involved" section turns on. Left empty it stays visibly disabled
rather than linking somewhere broken.

## Branding

Palette and typefaces are taken from the league site (orange on black,
Russo One + Titillium Web) so the three PRL sites read as one
organisation. `assets/logo.png` and `assets/favicon.png` are copies of the
league's.
