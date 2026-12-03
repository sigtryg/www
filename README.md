# sigtryg.ca

Site marketing **statique** de Sigtryg (hors monorepo Pelican).

| | |
|---|---|
| Sources | `public/` |
| Prod actuelle | **GitHub Pages** + DNS Cloudflare (`sigtryg.ca` → `sigtryg.github.io`) |
| Option CF Pages | workflow manuel + token Pages dans 1Password |

## Local

```bash
npx --yes serve public -p 4173
```

## Secrets GitHub (`sigtryg/www`)

| Secret | Source |
|---|---|
| `OP_SERVICE_ACCOUNT_TOKEN` | SA `sigtryg-www-gha` (vault `Pelican-dev` read) — aussi dans `op://Pelican-dev/op_service_account_www` |
| `CLOUDFLARE_API_TOKEN` / `ACCOUNT_ID` | legacy (workflow GH Pages n’en a plus besoin) |

## DNS (déjà posé via `op://Pelican-dev/cloudflare_token`)

- `sigtryg.ca` CNAME → `sigtryg.github.io` (proxied)
- `www.sigtryg.ca` CNAME → `sigtryg.github.io` (proxied)

## Activer Cloudflare Pages (optionnel)

Le token DNS actuel **n’a pas** `Account.Cloudflare Pages:Edit`.

1. [Créer un API Token](https://dash.cloudflare.com/profile/api-tokens) — template **Edit Cloudflare Pages** (+ Account Read).
2. Remplacer la valeur de `op://Pelican-dev/cloudflare_pages_token` (Secure Note `notesPlain`).
3. Une fois : `npx wrangler pages project create sigtryg-www`
4. Actions → **Deploy Cloudflare Pages** → Run workflow.
5. Custom domain `sigtryg.ca` sur le projet Pages (puis retirer le CNAME GitHub si tu bascules).

## Contenu

`index.html`, `privacy.html`, `CNAME`, `_headers`, `robots.txt`, `sitemap.xml`
