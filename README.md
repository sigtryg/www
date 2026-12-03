# sigtryg.ca

Site marketing **statique** de Sigtryg (hors monorepo Pelican).

- Sources : `public/`
- Hébergement : **Cloudflare Pages** (`sigtryg-www`)
- CI : `.github/workflows/deploy-pages.yml` sur push `main`

## Aperçu local

```bash
npx --yes serve public -p 4173
# → http://127.0.0.1:4173
```

## Secrets GitHub (repo `sigtryg/www`)

| Secret | Rôle |
|---|---|
| `CLOUDFLARE_API_TOKEN` | Token API avec **Account · Cloudflare Pages · Edit** (+ Zone DNS si tu gères le custom domain en API) |
| `CLOUDFLARE_ACCOUNT_ID` | ID compte Cloudflare |

Le token Pelican `cloudflare_token` (zone `sigtryg.ca`) peut convenir s’il a déjà Pages Edit ; sinon crée un token dédié « Sigtryg www ».

## Première mise en ligne

1. Créer le projet Pages (une fois) :
   ```bash
   npx wrangler pages project create sigtryg-www --production-branch=main
   ```
2. Ajouter les secrets repo ci-dessus.
3. Push sur `main` (ou *Actions → Deploy Cloudflare Pages → Run*).
4. Domaine custom dans Cloudflare Pages → **Custom domains** → `sigtryg.ca` (+ `www` si voulu).  
   La zone DNS `sigtryg.ca` est déjà chez Cloudflare (voir Pelican `SES_SIGTRYG_DNS.md`).

## Contenu

| Fichier | |
|---|---|
| `index.html` | Accueil |
| `privacy.html` | Confidentialité (ébauche Loi 25) |
| `_headers` | CSP / sécurité Pages |

Pas de build step : HTML/CSS only.
