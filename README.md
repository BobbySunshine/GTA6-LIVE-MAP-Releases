# GTA VI LIVE MAP — Releases

**Carte interactive et GPS en direct • Windows x64 • Mode solo**

Compagnon communautaire développé par **PhX**, indépendant de Rockstar Games. Chaque PC héberge sa propre carte et ses données.

## Première bêta

Candidat : **v0.5.0 · build 33** (`v0.5.0-preview.33`).

La première bêta est en préparation. Aucun installeur n'est encore publié. Après validation du paquet et des droits de redistribution, le téléchargement sera disponible dans [Releases](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/releases).

## Fonctionnalités

- Carte locale interactive, suivi du personnage et tracé GPS natif.
- Choix d'une destination depuis la carte et navigation dans le jeu.
- Accès mobile par QR code sur le réseau privé du PC.
- Association navigateur persistante (90 jours, révocable) et reprise des requêtes au réveil ; validation Android en cours.
- Annotations et données personnelles conservées localement.
- Mises à jour signées, installation silencieuse et redémarrage du compagnon ; patchs différentiels pour les versions compatibles.

## Installation et utilisation de la bêta

1. Télécharger le Setup de la préversion depuis la page Releases lorsqu'il sera disponible.
2. Fermer GTA VI pour la première installation et confirmer le dossier du runtime de jeu compatible demandé par le Setup.
3. Lancer le compagnon puis le jeu en mode solo.
4. Ouvrir la carte depuis Windows ou scanner le QR code depuis un téléphone connecté au même réseau privé.
5. Pour les versions suivantes, utiliser l'icône de recherche des mises à jour du compagnon.

**Prérequis :** Windows 10 22H2 ou Windows 11 x64, navigateur moderne, runtime de jeu compatible VISE 1.0.2.1 déjà installé. Le jeu et son runtime ne sont pas fournis. Le Setup propose une autorisation de pare-feu facultative limitée au serveur local, au réseau privé et au TCP 8788.

Une bêta peut encore comporter des bugs. En cas de problème, relever la version du compagnon, la configuration Windows, le runtime de jeu et les étapes de reproduction. Ne jamais transmettre de QR code, de cookies, de clés privées ou de sauvegardes personnelles.

## Distribution et sécurité

Le dépôt de sources reste distinct. Le canal HTTPS utilisera un manifeste signé (`stable.json`) et des empreintes SHA-256. Les patches compatibles ne modifient ni les modules GPS, ni le runtime Python, ni le composant pare-feu. Un Setup complet demeure disponible en secours pour les versions publiées.

Crédits cartographiques : GTADB et contributeurs, Open GTA 6 Map, CC BY 4.0. Les ressources et marques restent la propriété de leurs titulaires. Projet non officiel, sans affiliation avec Rockstar Games.
