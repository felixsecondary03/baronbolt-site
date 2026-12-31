# Baron Bolt's Towers – website

https://baronbolt.com/ : the public pages for the game **Baron Bolt's Towers** (called Boom & Defend
until 1.7; `com.boomdefend.game`, Android, iPhone and browser).

- `index.html` – start page, generated from the game's source (`npm run legal` in the game repository
  writes `docs/index.html`); its pictures: `node scripts/store-shots/site-shots.cjs` there
- `privacy-policy.html`, `impressum.html` – newer than the generated ones: do not overwrite them with `docs/`
- `go/` – sends phones to their store; `?r=<name>` tells the Play Console which post it was
- `play/` – the game's web build, for challenge links (`/play/?c=d2026-11-24&s=12450`). Update it from the
  game repository: `npm run build && node scripts/site-play.mjs`
- `img/`, `fonts/` – served from here: no outside requests

Custom domain via `CNAME`; DNS at Strato: A record `185.199.108.153`, `www` CNAME
`felixsecondary03.github.io`. The former address boomanddefend.com (repository `boom-and-defend-site`)
forwards here; keep it, old posts and app versions link to it.
