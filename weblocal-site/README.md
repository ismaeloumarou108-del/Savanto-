# Weblocal Agency — site vitrine 3D

Site statique (HTML / CSS / JS) avec une scène Three.js : un repère de carte (pin) qui se déplace
et change de couleur au fil du scroll, puis se démultiplie en fin de page (visibilité → croissance).

## Lancer
    cd weblocal-site && python3 -m http.server 8000   # puis http://localhost:8000
(Les polices sont chargées en module : utiliser un serveur HTTP, pas `file://`.)

## Modifier le code 3D
`src/main.js` est la source ; `assets/app.js` est le bundle minifié (three.js inclus).
    npm i three esbuild
    npx esbuild src/main.js --bundle --minify --format=iife --target=es2020 --outfile=assets/app.js

## À personnaliser
- E-mail de contact : `contact@weblocalagency.com` dans `index.html` (placeholder)
- Palette : variables CSS en haut de `assets/style.css`

## Mise en ligne sur weblocalagency.com
Le dossier `weblocal-site/` est un site statique : il se dépose tel quel sur n'importe quel hébergement statique
(Netlify, Vercel, Cloudflare Pages, GitHub Pages, OVH…). Une fois déployé :
1. Dans l'hébergeur, ajouter le domaine `www.weblocalagency.com` (et `weblocalagency.com` en redirection vers `www`).
2. Chez le registrar du domaine, modifier les enregistrements DNS comme indiqué par l'hébergeur
   (en général : `CNAME www → <votre-site>.<hébergeur>` et `A`/`ALIAS` pour le domaine nu).
3. Ne pas toucher aux enregistrements `MX` (ils font fonctionner l'e-mail contact@weblocalagency.com).
URL canonique, `sitemap.xml` et `robots.txt` pointent déjà vers https://www.weblocalagency.com/.
