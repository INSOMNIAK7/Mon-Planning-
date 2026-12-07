# Mon planning

Application de consultation du planning de travail (planning 2027), installable sur iPhone, Samsung et tablettes.

## Mise en ligne sur GitHub Pages

1. Créer un dépôt (par exemple `mon-planning`) sur le compte GitHub.
2. Déposer à la racine du dépôt le contenu de ce dossier : `index.html`, `manifest.webmanifest`, `sw.js`, les fichiers `icon-180.png`, `icon-192.png`, `icon-512.png`.
3. Dans le dépôt : **Settings → Pages → Source : Deploy from a branch → main / (root)**.
4. L'adresse apparaît après une minute : `https://<compte>.github.io/mon-planning/`.

## Installation sur le téléphone

- **iPhone (Safari)** : ouvrir l'adresse → bouton Partager → « Sur l'écran d'accueil ».
- **Samsung (Chrome ou Samsung Internet)** : ouvrir l'adresse → menu ⋮ → « Installer l'application » ou « Ajouter à l'écran d'accueil ».

L'appli s'ouvre alors en plein écran comme une appli native et reste consultable hors connexion.

## Mettre à jour le planning

Version prototype : le planning est intégré au fichier `index.html`. Pour le mettre à jour, régénérer `index.html` à partir du nouveau fichier Excel, puis le remplacer dans le dépôt. Tous les téléphones reçoivent la nouvelle version à la prochaine ouverture avec du réseau.

## Confidentialité

Un site GitHub Pages est public : toute personne qui a l'adresse peut voir les noms et horaires. Le mode sécurisé (identifiant par salarié) est prévu pour un déploiement auprès des équipes.
