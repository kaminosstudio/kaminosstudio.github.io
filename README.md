# Kaminos Studio GitHub Pages Site

Mini-site statique pour Kaminos Studio, destiné à héberger la politique de confidentialité du jeu Android **Mirage** pour Google Play Console.

Le site est volontairement simple :

- HTML et CSS uniquement ;
- aucune dépendance externe ;
- aucun tracking ;
- aucun analytics ;
- aucun cookie ;
- aucun outil de build.

## Structure

```text
/
├── index.html
├── privacy/
│   └── mirage/
│       └── index.html
├── assets/
│   ├── css/
│   │   └── style.css
│   └── img/
│       ├── logo-kaminos-square.png
│       ├── logo-kaminos-symbol.png
│       └── logo-kaminos-horizontal.png
├── robots.txt
├── sitemap.xml
├── .nojekyll
└── README.md
```

## Logos

Place les fichiers suivants dans `assets/img/` :

- `logo-kaminos-square.png`
- `logo-kaminos-symbol.png`
- `logo-kaminos-horizontal.png`

Le site utilise `logo-kaminos-horizontal.png` dans l'en-tête et `logo-kaminos-symbol.png` comme favicon.

## GitHub Pages

1. Crée un repository GitHub, par exemple `kaminos-studio`.
2. Ajoute tous les fichiers de ce dossier au repository.
3. Dans GitHub, ouvre `Settings` puis `Pages`.
4. Dans `Build and deployment`, choisis `Deploy from a branch`.
5. Sélectionne la branche `main` et le dossier `/root`.
6. Sauvegarde.

GitHub Pages publiera ensuite le site à une URL de ce type :

```text
https://USERNAME.github.io/kaminos-studio/
```

## Sitemap

Remplace `USERNAME` dans `sitemap.xml` par ton nom d'utilisateur GitHub.

Si le nom du repository n'est pas `kaminos-studio`, remplace aussi `kaminos-studio` par le nom exact du repository dans `sitemap.xml` et `robots.txt`.

## URL à copier dans Google Play Console

```text
https://USERNAME.github.io/kaminos-studio/privacy/mirage/
```

Remplace `USERNAME` par ton nom d'utilisateur GitHub.
