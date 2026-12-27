# liveband.ru archive: notes for agents

Static archive of liveband.ru, built by `scripts/build.sh` (`scripts/generate.py`) into
`liveband-site/` and deployed by Cloudflare Pages on every push to `main`
(project `livebandru-arc`).

## Cloudflare setup

**`functions/_middleware.js`** serves band and club media from R2. Every run counts against
the account's 100,000/day Workers quota, which is shared with blues.ru and other sites.
Over quota, media returns 404.

**`_routes.json`** lists the only URLs that run the middleware; everything else is static
and free. `generate.py` copies it into the site. If you add a media type or folder to the
middleware, add its URL pattern there too, or it will return 404. Patterns are
case-sensitive.

**`www-redirect/`** is a separate Pages project, `liveband-www-redirect`, that sends
`www.liveband.ru` to `liveband.ru`, keeping path and query string. `_routes.json` matches
paths, not hostnames, so the main project cannot do this for static pages. Do not attach
`www.liveband.ru` to `livebandru-arc`: it would serve a duplicate of the site.
- Change it only if the canonical host changes.
- Pushing this repo does NOT deploy it. Deploy by hand: Cloudflare dashboard → Workers &
  Pages → `liveband-www-redirect` → Create deployment → Production → upload the folder.
- Check: `curl -sI 'https://www.liveband.ru/band/?a=1'` → 301 to `https://liveband.ru/band/?a=1`

**DNS**: keep `liveband.ru` and `www.liveband.ru` **DNS only** (grey cloud). The Cloudflare
proxy blocks visitors from Russia. Cloudflare may turn it on when a custom domain is added
or moved, so check it afterwards.

## Photos on Blues.Ru

Band pages link to photo albums on blues.ru ("Фото на Blues.Ru"). The list is
`data/bluesru_photos.json`, a copy of `https://blues.ru/photo/artists.json`; the build never
contacts blues.ru. After galleries or their tags change there, copy the file again:
`curl -sf https://blues.ru/photo/artists.json -o data/bluesru_photos.json`. A gallery names
its bands in `liveband_tags` (blues.ru repo), so a renamed band token must be changed there too.
Thumbnails load from blues.ru.
