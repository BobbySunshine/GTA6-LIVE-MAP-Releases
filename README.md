# GTA VI LIVE MAP

**Carte et GPS en direct pour GTA VI · Windows x64 · Mode solo · PhX**

[![Dernière version](https://img.shields.io/github/v/release/BobbySunshine/GTA6-LIVE-MAP-Releases?style=flat-square&label=version)](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/releases/latest)

## Télécharger GTA VI LIVE MAP 1.0.0

**Première version publique : v1.0.0.**

[**Télécharger le Setup Windows**](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/releases/download/v1.0.0/GTA6LiveMap-Setup-1.0.0.exe) · [Notes de version et empreinte](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/releases/tag/v1.0.0) · [Signaler un problème](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/issues/new)

Le Setup pèse environ **59,2 Mio**. Télécharger le fichier `.exe`, puis consulter le fichier `.exe.sha256` de la même release pour vérifier son empreinte. Les archives « Source code » ne sont pas l'application.

## Ce que fait le compagnon

- **Carte locale** : atlas de Leonida, recherche de lieux et catégories, modes jour/nuit et repères personnels.
- **GPS en direct** : position, orientation, personnage et vitesse, avec le véritable tracé reçu du jeu.
- **Navigation bidirectionnelle** : sélectionner un point d'intérêt depuis la carte pour poser une destination dans le jeu, suivre le trajet et l'annuler.
- **Tableau de bord véhicule** : modèle reconnu, carburant, moteur et carrosserie lorsque les données sont disponibles.
- **Portraits automatiques** de Jason et Lucia : ils suivent les images régénérées par le jeu, notamment après un changement de tenue en cabine ou un passage chez le coiffeur.
- **Accès mobile** : QR code intégré, association persistante et ouverture dans le navigateur du téléphone ou de la tablette.

Chaque PC héberge sa propre carte et son service. Aucun abonnement ni compte externe n'est requis pour utiliser le compagnon. Les portraits et les données de partie restent sur le PC.

## Installation

Le Setup installe l'application complète : interface Windows, serveur local, atlas et quatre modules natifs. **Fermer le jeu et le compagnon avant l'installation.**

1. Enregistrer sa partie, fermer GTA VI et quitter le compagnon depuis son icône de notification.
2. Lancer `GTA6LiveMap-Setup-1.0.0.exe`.
3. Sélectionner le launcher habituel si plusieurs installations sont détectées : son chemin est prérempli. Sinon, confirmer ou parcourir vers le dossier contenant `vodka.exe` ou `larp.exe`.
4. Laisser le Setup contrôler les prérequis, l'atlas, le serveur, les trois modules GPS et le module portraits. VISE est téléchargé depuis sa source officielle s'il manque.
5. Si souhaité, cocher l'accès mobile par le pare-feu. Son application déclenche une demande UAC et reste limitée au réseau privé, au sous-réseau local et au TCP 8788.
6. Relancer normalement le compagnon et le jeu.

Le Setup conserve le runner et ses réglages ; il ne purge pas le cache des shaders. Les données locales du compagnon sont conservées. Aucun Python, Git ou compilateur n'est à installer séparément sur le PC utilisateur.

Avec Americas Launcher et VODKA, le dossier du runner se trouve généralement ici :

```text
%LOCALAPPDATA%\AmericasLauncher\sources\vodka\target\release
```

## Utiliser la carte

**Sur PC :** ouvrir GTA VI LIVE MAP, puis cliquer sur « Ouvrir la map ».

**Sur mobile :** connecter le téléphone au même réseau privé que le PC, scanner le QR code et ouvrir la page. L'association peut rester valable 90 jours avec la même adresse IP et le même port.

La croix masque le compagnon dans la zone de notification. Pour l'arrêter, clic droit sur son icône puis « Quitter ». Le menu permet aussi de révoquer les accès navigateur.

Les portraits changent lorsque le jeu les régénère. Un accessoire modifié depuis la roue peut attendre la prochaine régénération ; le compagnon reprend le portrait réellement produit.

## Compatibilité

| Composant | Référence |
| --- | --- |
| Système | Windows 10 22H2 ou 11, x64 |
| Runner validé | VODKA ad61e45 |
| Launcher de référence | Americas Launcher v3.2.1 |
| Prérequis | VISE 0.4.0, installé par le Setup si nécessaire |
| Profil du jeu | 1.0.2.1 |
| Autres runners | Détection possible ; compatibilité en jeu à valider |
| Multijoueur / coop | Non pris en charge |

Le jeu et son runner doivent déjà être installés et fonctionner. La détection d'un dossier ne prouve pas sa compatibilité.

Le GPS, le tracé natif, les données véhicule et les portraits ont été validés en partie réelle sur la configuration de référence. Les changements de tenue et de coiffure sont confirmés. Les tests Windows et Linux réussissent ; la compatibilité avec d'autres configurations est indiquée dans le tableau ci-dessus.

## Réseau et confidentialité

Le compagnon dispose d'une recherche de versions signées. Les téléchargements sont vérifiés par un manifeste RSA-3072 et des empreintes SHA-256.

Le serveur utilise le port **TCP 8788** sur le réseau privé. Ne pas exposer ce port à Internet. Ne jamais publier un QR code, un cookie, une sauvegarde personnelle ou un journal contenant des informations privées. L'association navigateur est authentifiée et révocable.

Le compagnon s'installe sous `%LOCALAPPDATA%\Programs\GTA6LiveMap\app`. Les annotations, portraits et associations sont conservés dans `data/`, hors du Setup distribué.

## Dépannage

| Problème | À vérifier |
| --- | --- |
| Runner non détecté | Choisir le dossier contenant `vodka.exe` ou `larp.exe`, pas le dossier des données du jeu. |
| « Jeu absent » ou « Sonde absente » | Jeu en solo, runner compatible, quatre modules chargés ; relancer le jeu après leur installation. |
| Téléphone inaccessible | Même réseau privé, profil Windows privé, règle de pare-feu et absence d'isolation Wi-Fi. |
| Portrait absent ou ancien | Module portraits installé et portrait régénéré par le jeu, par exemple après sortie de cabine. |
| Jauges véhicule absentes | Véhicule et données natives disponibles ; aucune mesure n'est simulée. |
| Échec de démarrage du serveur | Consulter les journaux d’installation et vérifier les dépendances avec le Setup. |

Les journaux d'installation se trouvent dans `app\logs` : `setup-prerequisites.log`, `setup-modules.log` et `setup-check.log`. Les journaux de mise à jour sont sous `%LOCALAPPDATA%\GTA6LiveMap\updates`.

[Ouvrir un ticket](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/issues/new) en précisant la version du compagnon, le runner et sa révision, le navigateur, les étapes et le résultat observé. Retirer les informations personnelles des extraits de journaux.

## Crédits

Développement : **PhX**. Données cartographiques : [GTADB](https://github.com/rolux/gtadb.org) et [Open GTA 6 Map](https://github.com/fbritoferreira/gta6), CC BY 4.0. [Leaflet](https://leafletjs.com/), [VISE](https://github.com/letilav0/VISE), Python et les dépendances conservent leurs licences respectives.

Application communautaire **non officielle**, indépendante de Rockstar Games et de Take-Two Interactive. Les droits sur les marques et ressources originales restent à leurs titulaires. Ce dépôt contient la distribution et le canal signé ; les sources sont maintenues dans un dépôt privé distinct.
