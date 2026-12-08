# OpenWA branded build — Khan Sir's AI Academy

## Source
- Upstream: https://github.com/rmyndharis/OpenWA.git (official repo, MIT)
- Version pinned: **v0.23.1** — commit `e5d08f5a6dbb8bd6c3238d8c6125e462941e488e`
  (package.json `0.23.1`, the exact version already running live at
  https://whatsappsrm.khansirai.cloud — NOT latest v0.36, so plugins,
  sessions and behaviour stay as they are today).
- User approval: 2026-12-09 01:42 IST, user said in plain words
  "Haan, branded build aage badhao", accepting the risk of processing
  this cloned repo.

## Brand applied
- Name: **Khan Sir's AI Academy** (everywhere the dashboard showed "OpenWA")
- Logo source: `~/workspace/khan-sir-logo-small.jpg` (800x800 JPEG, ~128 KB)
  - `dashboard/public/openwa_logo.webp` — replaced, same path/name,
    Khan logo converted to WebP 512x512, 49,046 bytes (original was 2588x2584).
    Renders at 28px in the sidebar and 127px on the login page.
  - `dashboard/public/favicon.svg` — replaced, same path/name, SVG wrapping
    an embedded 128x128 JPEG of the Khan logo (10,638 bytes). No HTML change needed.

## Files changed (22 files)
- `dashboard/src/i18n/locales/*.json` (13 files: ar, de, en, es, fr, he, it,
  ko, pt-BR, te, tr, zh-CN, zh-HK) — `common.appName` "OpenWA" →
  "Khan Sir's AI Academy", plus 7 other product-name strings per locale
  (Infrastructure built-in descriptions, backup `invalidFile`, Plugins
  description + install-modal `catalogHint`). All 13 locales still parse
  as valid JSON; brand name stays in English (Latin script) in every locale,
  as "OpenWA" did before.
- `dashboard/src/components/Layout.tsx` — logo `alt` text x2 (expanded +
  collapsed sidebar) → "Khan Sir's AI Academy".
- `dashboard/src/pages/Login.tsx` — logo `alt` text → "Khan Sir's AI Academy".
- `dashboard/src/pages/Plugins.tsx` — hardcoded English fallback of the
  plugin-catalog hint (only shows if a locale key is missing).
- `dashboard/src/hooks/useDocumentTitle.ts` — tab-title suffix
  `" | OpenWA"` → `" | Khan Sir's AI Academy"`.
- `dashboard/index.html` — static `<title>OpenWA</title>` →
  `<title>Khan Sir's AI Academy</title>` (initial tab title).
- `dashboard/src/components/Layout.css` — `.brand-name` now wraps at
  0.95rem/line-height 1.2. WHY: the full name is ~200px wide at the old
  1.125rem bold, but the sidebar text area is only ~172px (260px sidebar
  minus padding, 28px logo and gap) with nowrap + overflow:hidden, so the
  full name would have clipped. It now shows on two lines. No short name
  was invented; the full name is used everywhere.
- `src/config/swagger.config.ts` — Swagger/API-docs title "OpenWA API" →
  "Khan Sir's AI Academy API" (title string only).
- `dashboard/public/openwa_logo.webp`, `dashboard/public/favicon.svg` —
  assets above.

## Deliberately left as "OpenWA"
- `login.footer` in all 13 locales: "Made with ❤️ by Yudhi Armyndharis
  and the OpenWA Community" — upstream attribution/credit, not product
  branding. It still renders in the login-page footer.
- Code comments (`useInfraConfigForm.ts`, `services/api.ts`), the
  `minOpenWAVersion` / `testedOpenWAVersion` API field names (plugin API
  contract — must not change), and a `console.warn` prefix in
  `utils/urlSecurity.ts` — none of these are visible in the UI.
- Login page "View Documentation" link still points to
  https://docs.open-wa.org and the GitHub icon still links to
  https://github.com/rmyndharis/OpenWA (upstream docs/source, not branding).
- Version number unchanged: package.json stays `0.23.1`.

## What was NOT changed
No engine, API, plugin, database, port, env-var or functional change.
No deploy, no GitHub push, no Coolify/live-service touch — workspace only.

## Build (next step — NOT done yet)
From this directory, on a machine with Docker (the VPS already has it):

```bash
cd ~/workspace/openwa-branded   # or the pushed repo clone on the VPS
docker build -t openwa-khan:0.23.1 .
```

The repo's own `Dockerfile` is multi-stage (Node 22 builder → slim runtime)
and `docker-compose.yml` already builds the `openwa-api` service from
`context: . / dockerfile: Dockerfile`, so this also works:

```bash
docker compose build openwa-api
```

Expected build time is several minutes (npm ci + Vite dashboard build).
Verify the built image serves the dashboard and shows the Khan logo/name
before pointing any live service at it.

## Coolify switch (next step — NOT done yet)
Live service: Coolify project "OpenWA",
service `openwa-with-postgresql-and-redis-u91tqw0tsbn1levensijtqnk`,
currently on image `ghcr.io/rmyndharis/openwa:0.23.1` with Postgres + Redis
containers, domain https://whatsappsrm.khansirai.cloud, port 2785.

To switch, change ONLY the `openwa-api` image to the new branded image
(`openwa-khan:0.23.1` — push it to a registry Coolify can pull from, or
build it on the VPS where Coolify can see the local image). Keep everything
else identical:
- same persistent volume mounted at `/app/data` (holds `.api-key`,
  `main.sqlite`, media, plugins, sessions — DO NOT delete or replace it,
  or all sessions + the API key are lost),
- same Postgres + Redis services, same env vars, same domain
  https://whatsappsrm.khansirai.cloud, same port 2785,
- then redeploy and verify: login page shows Khan logo + "Khan Sir's AI
  Academy" tab title, sidebar shows Khan logo + name on two lines,
  `/api/health` still returns `{"status":"ok"}`, and existing sessions
  still show in Sessions (0 sessions at last check — none paired yet).

Rollback: point the image back to `ghcr.io/rmyndharis/openwa:0.23.1` and
redeploy; the `/app/data` volume is untouched by the image switch, so the
API key and data survive.
