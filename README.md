# Landing page

A single static page that links to my two browser games and explains how they're best played:

- [Scrap Siege](https://scrap-siege.javaseeme.workers.dev/): couch co-op against robots
- [DeadGrid](https://deadgrid.javaseeme.workers.dev/): online co-op zombie survival

Everything is in `public/` (plain HTML and CSS, no build step, no scripts). It's served by a
Cloudflare Worker with static assets only (`wrangler.jsonc`).

```sh
npm install          # once; wrangler needs Node 22+
npx wrangler dev     # http://localhost:8787
npx wrangler deploy  # → games.javaseeme.workers.dev
```

The screenshots in `public/img/` come from the games themselves (DeadGrid in a headless browser,
Scrap Siege with its `SCRAP_SIEGE_SHOT` mode).
