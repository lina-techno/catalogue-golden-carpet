# Golden Carpet — Catalogue interactif

**🌐 Démonstration Vercel :** [https://catalogue-golden-carpet-lina-a760.vercel.app](https://catalogue-golden-carpet-lina-a760.vercel.app)

**📂 Code source GitHub :** https://github.com/lina-techno/catalogue-golden-carpet

![Documentation](https://img.shields.io/badge/documentation-fran%C3%A7ais-26507c) ![Déploiement](https://img.shields.io/badge/Vercel-production-brightgreen)

---

## Présentation

Catalogue numérique de tapis de mosquée, adapté aux téléphones et entièrement accessible en arabe. Il intègre une galerie de modèles, des fiches produits, des moyens de contact et un mode hors ligne après installation du contenu.

## Fonctionnalités

- Galerie responsive, filtres et aperçu détaillé des modèles.
- Présentation des coloris et des matières selon les modèles.
- Contact via les coordonnées commerciales configurées dans le site.
- Application web installable (PWA) avec icônes et manifeste.
- Préchargement hors ligne des ressources par Service Worker.
- Interface arabe et prise en charge du sens RTL.

## Stack technique

**HTML5 · CSS3 · JavaScript · PWA · Service Worker · Web App Manifest**

Le projet conserve une architecture légère et indépendante ; aucune migration de framework n’a été introduite inutilement.

## Structure du projet

```text
catalogue/
├── index.html                 # Catalogue et interface
├── assets/ et images/         # Photographies et ressources graphiques
├── icons/                     # Icônes d’installation
├── fonts/                     # Polices hébergées localement (selon le projet)
├── manifest.webmanifest       # Métadonnées PWA
├── sw.js                      # Cache hors ligne
├── tests/test_pwa.py          # Tests navigateur (si disponibles)
├── vercel.json                # En-têtes HTTP
└── README.md
```

## Installation locale

```bash
python -m http.server 8000
```

Ouvrir **http://localhost:8000** dans un navigateur moderne. Le mode PWA nécessite HTTPS en production ou localhost en développement.

## Déploiement sur Vercel

1. Publier les fichiers à la racine du dépôt GitHub correspondant, sans les fichiers ignorés.
2. Dans Vercel, installer **l’intégration GitHub** pour le compte ou l’organisation qui détient le dépôt. Cette intégration n’était pas encore installée dans l’équipe vérifiée.
3. Importer le dépôt, sélectionner la branche `main` et conserver le répertoire racine `./`.
4. Pour le projet statique, utiliser le préréglage « Other » (aucune commande de build, aucun répertoire de sortie).
5. Déployer puis **remplacer la ligne « Démonstration Vercel » tout en haut** par l’URL de production réellement retournée par Vercel. Ne pas présenter une adresse théorique comme une application active.
6. Vérifier la page d’accueil, les principaux parcours, les ressources statiques et les journaux de déploiement.

Une fois la liaison GitHub ↔ Vercel établie, les changements poussés sur `main` peuvent déclencher automatiquement un nouveau déploiement.

## Qualité et maintenance

- Éditer la configuration locale dans des variables d’environnement non versionnées ; ne jamais publier de clés, jetons ni mots de passe.
- `.gitignore` exclut les secrets, dépendances, caches et sorties de build, tout en conservant les sources et les ressources essentielles.
- `.editorconfig` et `.gitattributes` harmonisent les fins de ligne et l’indentation.
- Les vérifications JavaScript disponibles utilisent `node --check` ; les projets Node peuvent être testés avec `npm test`.
- Les fichiers de licence et les crédits liés aux ressources tierces doivent être conservés.

## Licence et contributions

Consultez le fichier `LICENSE` lorsqu’il est présent. Les images, typographies, données historiques et bibliothèques externes peuvent disposer de droits distincts. Les contributions doivent préserver les fonctionnalités existantes et accompagner toute correction d’une vérification reproductible.
