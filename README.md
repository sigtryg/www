# sigtryg.ca

Site marketing **statique** de Sigtryg (hors monorepo Pelican).

- Sources : `public/`
- Déploiement principal : **GitHub Pages** (push `main`)
- Optionnel : **Cloudflare Pages** (`workflow_dispatch` + secrets)

## Aperçu local

```bash
npx --yes serve public -p 4173
```

## GitHub Pages (actif)

1. Repo **public** (Pages gratuit pour les orgs Free).
2. Settings → Pages → Source = **GitHub Actions**.
3. Après deploy : URL du type `https://sigtryg.github.io/www/`  
   (ou racine user/org pages selon config).

### Domaine `sigtryg.ca`

Dans Cloudflare DNS (zone déjà chez CF) :

| Type | Nom | Cible |
|---|---|---|
| CNAME | `@` ou `www` | `sigtryg.github.io` |

Puis GitHub → Settings → Pages → **Custom domain** → `sigtryg.ca` (HTTPS).

Si apex `@` : utilise un enregistrement CNAME flatten Cloudflare vers `sigtryg.github.io`.

## Cloudflare Pages (optionnel)

Secrets repo :

| Secret | |
|---|---|
| `CLOUDFLARE_API_TOKEN` | Account · Cloudflare Pages · Edit |
| `CLOUDFLARE_ACCOUNT_ID` | ID compte CF |

Créer une fois le projet : `npx wrangler pages project create sigtryg-www`  
Puis Actions → **Deploy Cloudflare Pages** → Run.

## Contenu

| Fichier | |
|---|---|
| `index.html` | Accueil |
| `privacy.html` | Confidentialité |
| `_headers` | Utile surtout sur CF Pages |
