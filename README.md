# Congo Group SARL — site web

Site vitrine de **Congo Group SARL**, bureau d'études et de services congolais : conseil, ingénierie et services pour un développement durable en RDC.

Version de **test** destinée à la validation par le client (non indexée par les moteurs de recherche).

## Contenu

- `index.html` — page unique (HTML, CSS et JavaScript sans dépendance ni étape de build)
- `img/` — images issues de la présentation de l'entreprise, compressées en WebP
- `.nojekyll` — sert les fichiers tels quels sur GitHub Pages

## Voir en local

Ouvrir `index.html` dans un navigateur, ou lancer un petit serveur :

```bash
python -m http.server 8000
```

puis ouvrir http://localhost:8000.

## Mise en ligne de la version finale

Avant la mise en production : retirer la balise `<meta name="robots" content="noindex, nofollow">` de `index.html`.
