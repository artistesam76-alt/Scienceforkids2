# Science Kids — site web bilingue

Site éducatif statique pour les 12–16 ans. Il contient 6 matières et 74 leçons : 13 en physique, 13 en chimie et 12 dans chacune des quatre autres matières, en français et en arabe.

## Fichiers
- `index.html`, `style.css`, `app.js` : interface du site.
- `lessons.json` : contenu des 73 leçons.
- `manifest.webmanifest` et `sw.js` : installation PWA et cache hors connexion.

## Mise en ligne gratuite avec GitHub Pages
1. Crée un dépôt GitHub public nommé `science-kids` (ou utilise ton dépôt existant).
2. Téléverse **tout le contenu du ZIP** à la racine du dépôt, en conservant les dossiers/fichiers.
3. Dans Settings → Pages, choisis `Deploy from a branch`, branche `main`, dossier `/ (root)`, puis Save.
4. GitHub affichera l’URL publique, généralement `https://TON-PSEUDO.github.io/science-kids/`.

## Hors connexion
Après une première visite en ligne, le navigateur met en cache l’application et les cours. Le service worker nécessite HTTPS (GitHub Pages le fournit).

## Administration et ajouts
Cette édition est un site statique public : elle ne comporte pas encore de comptes élèves ni de panneau administrateur sécurisé. Pour ajouter des leçons depuis un compte, il faudra connecter un backend (authentification + base de données). Ne mets jamais de mot de passe ou de clé secrète dans les fichiers publics.

## Contenu pédagogique
La leçon de chimie sur les équations inclut un laboratoire interactif pour équilibrer H₂ + O₂ → H₂O. Chaque leçon propose un objectif, un cours, un approfondissement, un exemple, une méthode, une application, un exercice avec correction, une question de réflexion, un rappel de sécurité adapté et un quiz. Les contenus et l’interface sont disponibles en français et en arabe.
Les leçons sont des supports d’initiation et de consolidation. Les activités expérimentales nécessitent l’encadrement d’un adulte et le respect des règles de sécurité.

© 2026 — Samir Berkaine — Développement Web. Tous droits réservés.
