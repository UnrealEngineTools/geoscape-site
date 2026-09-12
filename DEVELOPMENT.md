# Development & deployment notes

These existing operational notes are preserved from the previous README. Product pages are authoritative for current availability and purchase routes; older checkout or launch notes below may describe an earlier deployment.

# GeoScape — landing page

Marketing site for **GeoScape**, a native Unreal Engine tool that turns any location on Earth into a
to-scale level (auto-fetches OpenStreetMap buildings/roads + global elevation, builds Nanite
terrain/city).

Self-contained static pages — no build step, no dependencies. Deployed via Cloudflare Pages.

## Pages

- `index.html` — the marketing landing page (hero, how-it-works, what-it-builds, comparison,
  bring-your-own-data, pricing).
- `docs.html` — getting-started docs (`/docs`): requirements, install, first build, settings, the
  Blueprint/Python API, data sources, World Partition, and data licensing.
- `success.html` — post-purchase confirmation. Set this as the Polar checkout **success URL**
  (`https://geoscape.unrealtools.com/success`). It explains the onboarding steps.

## Before launch — set the checkout links

`index.html` uses two placeholder hrefs on the pricing buttons. Replace them once Polar is set up:

- `PLACEHOLDER_POLAR_FREE_URL` → the free / noncommercial product link
- `PLACEHOLDER_POLAR_COMMERCIAL_URL` → the paid commercial checkout link

Then set the Polar checkout **success URL** to `https://geoscape.unrealtools.com/success`.

## Local preview

```bash
python -m http.server 8080   # then visit http://localhost:8080
```

## Deploy / update

Hosted on **Cloudflare Pages** (project `geoscape-site`, domain `geoscape.unrealtools.com`) via
wrangler **direct upload** — pushing this repo does NOT auto-deploy. Run wrangler from a non-repo dir
so its `.wrangler` cache never lands in the repo:

```bash
D=$(mktemp -d) && cp index.html docs.html success.html favicon.svg "$D"/
cd "$D" && npx wrangler pages deploy . --project-name geoscape-site --branch main --commit-dirty=true
```

Requires a Cloudflare login once (`npx wrangler login`). `geoscape.unrealtools.com` is a subdomain of
the `unrealtools.com` Cloudflare zone; add it as a custom domain on the Pages project and DNS + cert
provision automatically.

Independent project, not affiliated with or endorsed by Epic Games or Unreal Engine. Map data ©
OpenStreetMap contributors (ODbL); elevation via AWS Terrain Tiles.
