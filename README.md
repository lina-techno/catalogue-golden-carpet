# Golden Carpet — catalogue interactif

**🌐 Déploiement Vercel :** _en attente d’une URL de production vérifiée_.

**📂 GitHub :** https://github.com/lina-techno/catalogue-golden-carpet

![Documentation française](https://img.shields.io/badge/Documentation-Fran%C3%A7ais-275f90) ![Stack](https://img.shields.io/badge/Stack-Web-444) ![Vercel](https://img.shields.io/badge/Vercel-%C3%A0%20configurer-lightgrey)

---

## À propos du projet

Catalogue arabe de tapis de mosquée avec galerie, recherche, coloris, fiches produit et contact commercial.

## Fonctionnalités

- Galerie responsive et recherche par modèle
- Aperçu des photographies et des matières
- Application web installable et consultation hors ligne
- Gestion du cache par Service Worker

## Stack technique

HTML5 · CSS3 · JavaScript · PWA · Service Worker · manifeste Web

## Architecture

`index.html · catalogue.js · catalogue.css · images/ · assets/ · manifest.webmanifest · sw.js`

## Démarrer localement

```bash
python -m http.server 8000
```

Puis ouvrir http://localhost:8000. Pour installer la PWA, utiliser localhost ou HTTPS.

## Déploiement Vercel

1. Ajouter le **code source de l’archive** à la racine de ce dépôt.
2. Installer l’intégration GitHub dans l’équipe Vercel **lina** ; sans cette liaison, Vercel refuse l’import automatique de ce dépôt.
3. Importer le dépôt sur Vercel, avec la branche de production `main` et la racine `./`.
4. Sélectionner « Other » sans commande de build et conserver `vercel.json` pour les en-têtes HTTP.
5. Valider les fonctionnalités et remplacer l’indication en tête de ce README par **l’URL Vercel réellement déployée**.

## Qualité et sécurité

- Versionner les sources, mais jamais les secrets ou les dépendances installées.
- Utiliser les fichiers `.gitignore`, `.editorconfig` et les vérifications de syntaxe.
- Conserver les licences et attributions des ressources tierces.
- Le contenu commercial et les médias doivent être autorisés pour une mise en ligne publique.

## Statut de livraison

La documentation et la configuration Git sont préparées. **La copie intégrale des fichiers de l’archive et son déploiement ne sont pas encore confirmés sur ce dépôt.**
