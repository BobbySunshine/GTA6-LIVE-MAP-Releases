<div align="center">

# GTA VI LIVE MAP

### Votre carte. Votre GPS. Votre partie, en direct.

**Compagnon Windows pour GTA VI en mode solo, développé par PhX.**

[![Version](https://img.shields.io/github/v/release/BobbySunshine/GTA6-LIVE-MAP-Releases?style=flat-square&label=version&color=24b9e8)](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/releases/latest)
![Statut](https://img.shields.io/badge/statut-b%C3%AAta-f0ad4e?style=flat-square)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4?style=flat-square)
![Vodka](https://img.shields.io/badge/VODKA-ad61e45-35a66f?style=flat-square)
![Mode](https://img.shields.io/badge/mode-solo-68788a?style=flat-square)
[![Downloads](https://img.shields.io/github/downloads/BobbySunshine/GTA6-LIVE-MAP-Releases/total?style=flat-square&label=t%C3%A9l%C3%A9chargements)](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/releases)

[**⬇ Télécharger le Setup Windows (dernière version)**](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/releases/latest) · [Dernière release](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/releases/latest) · [Toutes les versions](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/releases) · [Signaler un bug](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/issues/new)

*Application communautaire indépendante. Aucun compte externe requis. Vos données restent sur votre PC.*

</div>

---

## Présentation

GTA VI LIVE MAP transforme votre PC, votre smartphone ou votre tablette en véritable compagnon de navigation pour GTA VI. La carte ne se contente pas d'afficher des points d'intérêt : elle récupère la position et l'itinéraire GPS du jeu en direct, et permet d'envoyer une destination depuis le navigateur vers votre partie.

Le compagnon héberge lui-même sa carte et son service GPS. Il ne nécessite ni serveur distant, ni abonnement, ni application mobile supplémentaire. Un navigateur moderne suffit.

## Fonctionnalités

### 🗺️ Carte interactive

- Atlas local avec 31 022 tuiles cartographiques et niveaux de zoom multiples.
- Recherche des lieux et points d'intérêt, catégories traduites en français, filtres personnalisables.
- Icônes cartographiques, modes jour et nuit, plein écran selon le navigateur.
- Repères personnels et suivi manuel de la progression, conservés localement.

### 📍 GPS en temps réel

- Position, orientation et suivi automatique du personnage.
- Identification de Jason ou Lucia, vitesse et état à pied ou en véhicule lorsque ces données sont disponibles.
- Recentrage sur le personnage et navigation libre sur la carte.
- Affichage du véritable tracé GPS reçu du jeu, de la destination et de la distance restante lorsqu'elles sont disponibles.
- Navigation bidirectionnelle : sélection d'un point d'intérêt depuis la carte, pose du waypoint dans le jeu, confirmation et annulation de la destination.
- Détection des données périmées, du jeu absent ou des modules GPS indisponibles. Aucune position fictive n'est utilisée pour simuler un signal LIVE.

### 👤 Portraits automatiques (build 40)

- Portraits authentiques de Jason et Lucia, récupérés automatiquement depuis le jeu et affichés dans le volet.
- Actualisation lorsque le jeu régénère le portrait : changements de tenue en cabine et passage chez le coiffeur validés en jeu.
- Pixels et transparence conservés, images privées enregistrées sur le PC. Aucune capture personnelle n'est incluse dans le Setup.
- Les accessoires modifiés depuis la roue peuvent attendre la prochaine régénération du portrait par le jeu.

La compatibilité de référence est VODKA ad61e45 / profil VISE 1.0.2.1 ; les autres runners restent à valider.

### 🚘 Tableau de bord véhicule (build 37 et suivants)

- Identification du véhicule par son identifiant natif 64 bits, avec un catalogue VISE de 329 modèles.
- Affichage de la marque et du modèle lorsque le véhicule est reconnu.
- Vitesse, niveau de carburant, état du moteur et de la carrosserie en temps réel.
- Trois jauges compactes, avec changement de couleur lorsque le niveau est faible.
- Données indisponibles signalées par « — » ; aucun niveau inventé.
- Disparition automatique des jauges en quittant le véhicule ou en perdant le signal LIVE.
- À partir du build 38 : pictogramme marcheur à pied, pictogramme voiture en véhicule et suppression du sous-libellé conducteur/modèle technique redondant.

Ces nouveautés sont intégrées au volet existant sur PC et mobile. Les premières mesures (Declasse Tulip, carburant, moteur et carrosserie) ont été observées en jeu sur le poste de développement au build 37. La disponibilité des données varie selon le véhicule et le runtime.

### 📱 Accès mobile

- QR code intégré au launcher pour associer un smartphone ou une tablette.
- Accès via Chrome, Edge, Firefox, Safari ou un autre navigateur moderne compatible, depuis le même réseau privé.
- Association persistante pendant 90 jours, sur la même adresse IP et le même port.
- Reprise automatique des requêtes GPS au retour au premier plan et après une interruption réseau.
- Révocation des accès depuis le menu contextuel Windows.

La reconnexion mobile, introduite au build 33, est conservée dans les versions suivantes. Sa validation sur différents appareils Android et iOS fait partie de la bêta.

### 🖥️ Compagnon Windows autonome

- Launcher natif compact, QR code minimaliste et intégration dans la zone de notification.
- Ouverture de la carte dans le navigateur par défaut.
- Serveur local dédié et runtime Python embarqué.
- Setup avec gestionnaire de prérequis, contrôle des dépendances, de l'atlas, du serveur, des trois modules GPS et du module portraits.
- Détection des dossiers VODKA/LARP dans les emplacements connus, même sans VISE.
- Vérification et installation automatiques des prérequis manquants (depuis le build 35), sans confirmation VISE supplémentaire, avec contrôle SHA-256. Confirmation et sauvegarde en cas de remplacement d'un fichier existant différent.
- Aucun Python, Git, Visual Studio ou pip à installer séparément sur le PC utilisateur.

## Compatibilité

| Composant | Version / environnement | État |
| :--- | :--- | :--- |
| GTA VI LIVE MAP | [Dernière version publiée](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/releases/latest) | Bêta publique |
| Runner **VODKA** | **ad61e45** | Configuration de référence du développeur |
| Americas Launcher | **v3.2.1**, avec VODKA ad61e45 | Environnement de référence |
| Noyau VISE | **0.4.0** | Installé par le Setup si nécessaire ; validation en jeu sur PC neuf en cours |
| Profil du jeu VISE | **1.0.2.1** | Requis pour les modules GPS |
| Windows | 10 22H2 / 11, x64 | Systèmes cibles |
| Larpcity / CNF-Larp / Larp-AMD | Runners utilisant larp.exe | Détection des dossiers intégrée ; compatibilité en jeu à valider |
| Gimzzy / Darner | Autres runners | Compatibilité non validée |
| Multijoueur / coop | — | Non pris en charge |
| macOS / Linux | — | Pas de client natif distribué |

> [!IMPORTANT]
> La référence **ad61e45** est l'identifiant de révision du runner VODKA, et non le numéro de version de GTA VI LIVE MAP. Les versions ultérieures de VODKA ou d'autres runners peuvent nécessiter une adaptation des modules GPS. Le jeu et le runner doivent déjà être installés. VISE n'a plus besoin d'être installé manuellement : le Setup gère ce prérequis.

## Téléchargement et installation

### 1. Télécharger la version complète

| Fichier | Taille approximative | Utilisation |
| :--- | ---: | :--- |
| [Setup Windows x64](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/releases/latest) | Environ 60 Mio | **Première installation** ; fichier GTA6LiveMap-Setup-…-local.exe |
| Empreinte SHA-256 | — | Fichier .exe.sha256 dans les assets de la même release |
| Patch ZIP (si proposé) | Variable | Réservé au moteur de mise à jour et à sa base exacte |
| VISE 0.4.0 (si absent ou incomplet) | 4,2 Mio | Téléchargé automatiquement pendant l'installation |

Pour une première installation, télécharger le **Setup EXE de la dernière release**, dans la section Assets. Ne pas télécharger les ZIP différentiels ni les archives « Source code ». Les utilisateurs existants peuvent utiliser la recherche de mises à jour intégrée.

### 2. Installer le compagnon

1. Vérifier que le jeu et le runner VODKA sont déjà installés et fonctionnels. Il n'est pas nécessaire d'installer VISE au préalable.
2. Enregistrer sa partie puis fermer le jeu pour la première installation.
3. Exécuter le Setup de GTA VI LIVE MAP.
4. Si plusieurs launchers sont détectés, choisir celui utilisé pour jouer : son chemin est prérempli. Confirmer le dossier contenant vodka.exe ou larp.exe, ou parcourir vers un autre dossier si nécessaire.
5. Le clic normal sur Installer déclenche automatiquement le contrôle et l'installation des prérequis manquants. Une connexion Internet est requise si VISE est absent et non disponible en cache. Une confirmation reste possible en cas de conflit avec un fichier existant.
6. Le Setup vérifie et installe les trois modules GPS et le quatrième module dédié aux portraits. Les fichiers existants différents sont sauvegardés avant remplacement avec accord.
7. Autoriser, si souhaité, l'accès mobile sur le réseau privé via l'option du pare-feu. Son application déclenche une demande d'élévation Windows (UAC).
8. Terminer l'installation et lancer GTA VI LIVE MAP.

Le dossier proposé avec Americas Launcher et VODKA est généralement :

    %LOCALAPPDATA%\AmericasLauncher\sources\vodka\target\release

Le dossier sélectionné doit contenir l'exécutable du runner, par exemple vodka.exe ou larp.exe. Pour un emplacement personnalisé, sélectionner le dossier contenant cet exécutable, et non le dossier des données du jeu.

### Gestion automatique des prérequis (builds 34 et 35)

Le Setup conserve le runtime VISE existant s'il passe les contrôles de présence et de structure. Sinon, le gestionnaire télécharge automatiquement pendant l'installation l'[archive officielle VISE 0.4.0 Windows x64](https://github.com/letilav0/VISE/releases/tag/v0.4.0), vérifie sa taille et son SHA-256 épinglé, puis installe uniquement :

- xinput1_4.dll
- vise_core.dll
- profiles/1.0.2.1.json
- profiles/natives.1.0.2.1.json

Aucun mod facultatif VISE n'est ajouté. Les fichiers différents ne sont remplacés qu'après confirmation et sont sauvegardés sous %LOCALAPPDATA%\GTA6LiveMap\backups. Les autres plugins et réglages du runner sont préservés. Le Setup refuse de lancer le compagnon si les contrôles obligatoires échouent.

La détection automatique couvre les chemins connus, notamment les dossiers sources d'Americas Launcher. La sélection manuelle reste disponible pour les installations personnalisées ou multiples. Détecter un runner ne garantit pas sa compatibilité GPS en jeu.

L'installation du compagnon est effectuée par utilisateur, dans :

    %LOCALAPPDATA%\Programs\GTA6LiveMap\app

Le Setup prévoit un raccourci dans le menu Démarrer, un raccourci Bureau facultatif et la désinstallation standard de Windows.

### 3. Utiliser la carte

**Sur PC :** démarrer le compagnon et le jeu en mode solo, puis cliquer sur « Ouvrir la map ».

**Sur téléphone ou tablette :** connecter l'appareil au même réseau privé que le PC, scanner le QR code et ouvrir la page. Enregistrer cette adresse dans les favoris du navigateur.

Pour lancer une navigation, sélectionner un point d'intérêt et choisir « Définir comme destination ». Le tracé GPS apparaît lorsque le jeu fournit un itinéraire valide.

La fermeture de la fenêtre du compagnon le réduit dans la zone de notification. Pour arrêter complètement le service, clic droit sur son icône puis « Quitter ».

## Mises à jour intégrées

GTA VI LIVE MAP dispose d'un canal de distribution HTTPS hébergé sur GitHub.

Cliquer sur l'icône circulaire de mise à jour du launcher pour rechercher une version plus récente, puis confirmer l'installation.

Pour les mises à jour compatibles :

1. Seuls les fichiers modifiés sont téléchargés.
2. La signature et les empreintes des fichiers sont vérifiées.
3. Le compagnon se ferme, sauvegarde les fichiers concernés et applique le patch.
4. Le serveur et le compagnon redémarrent automatiquement.
5. La connexion au jeu reprend sans nécessiter de quitter GTA VI lorsque les composants GPS restent inchangés.

En cas d'incompatibilité du patch, le Setup complet reste disponible. Les changements de modules GPS nécessitent de fermer le jeu et de suivre l'installation guidée. Le rollback des fichiers modifiés est prévu en cas d'échec géré ; une coupure brutale peut nécessiter une réparation.

**Migration vers le build 40 : Setup complet obligatoire, avec le jeu fermé**, y compris depuis 38 ou 39. Cette version ajoute le module portraits ; aucun patch différentiel ni installation pendant la partie n'est proposé pour cette migration. Le Setup conserve le runner et son cache de shaders.

### Exemple : build 32 → 33

| Paquet | Taille réelle arrondie |
| :--- | ---: |
| Installation complète | 59,2 Mio |
| Mise à jour différentielle | 347 Kio |
| Réduction du téléchargement | **99,4 %** |

Cet exemple historique illustre la taille du patch 32 → 33. Depuis le build 36, les patches sont générés automatiquement pour jusqu'à 16 anciennes bases locales compatibles. Le client 36+ choisit la base exacte par version et empreinte du manifeste ; les anciens clients ne lisent qu'un descripteur historique.

Le build 37 introduit une nouvelle sonde native pour les véhicules : la migration depuis une version antérieure nécessite le Setup complet avec le jeu fermé. Le build 38 ne modifie pas cette sonde et peut être proposé sous forme de patch léger depuis le build 37, si le manifeste installé correspond exactement. Le Setup complet demeure disponible en secours. Les tailles réelles figurent dans les assets de chaque release.

Les mises à jour du compagnon utilisent une signature RSA-3072 du manifeste et des contrôles SHA-256. Cette signature interne est distincte d'une signature Authenticode Windows.

## Réseau et confidentialité

Le compagnon utilise un serveur local sur le port TCP **8788**. Pour l'accès mobile, le PC doit disposer d'une adresse IPv4 privée et être accessible depuis le téléphone.

- Pas de compte cloud ni de serveur de télémétrie externe nécessaire.
- La carte, les annotations et la progression sont hébergées localement.
- Les mises à jour et le premier téléchargement de VISE si nécessaire requièrent Internet ; l'utilisation locale n'en nécessite pas.
- La règle de pare-feu facultative limite l'accès au serveur dédié, au profil privé et au sous-réseau local.
- Les associations navigateur sont protégées par un cookie HttpOnly/SameSite Strict et une empreinte conservée localement.
- Le serveur mobile utilise HTTP sur le réseau privé. Ne pas exposer le port 8788 à Internet ni publier les QR codes.

Pour retirer un accès, se déconnecter depuis la carte. Pour retirer tous les accès associés, clic droit sur l'icône Windows du compagnon, puis « Révoquer les accès navigateur ».

## Dépannage

| Problème | Vérifications |
| :--- | :--- |
| Le Setup ne détecte pas le runner | Confirmer la révision VODKA et sélectionner le dossier contenant vodka.exe ou larp.exe (souvent target/release ou bin). |
| VISE est absent | Utiliser le Setup de la dernière release et laisser le jeu fermé. Le contrôle et l'installation sont automatiques. |
| Échec de l'installation de VISE | Vérifier Internet, les droits d'écriture sur le dossier du runner et le journal setup-prerequisites.log. Ne pas remplacer les DLL au hasard. |
| « Jeu absent » ou « Sonde absente » | Vérifier que GTA VI tourne en solo et que les modules GPS sont chargés. Si nécessaire, fermer puis relancer le jeu après installation. |
| La carte ne s'ouvre pas sur le téléphone | Vérifier le Wi-Fi, le profil réseau privé, le pare-feu et l'accessibilité du port 8788. Un réseau invité peut isoler les appareils. |
| La session mobile est perdue | Après migration d'une version antérieure au build 33, scanner une dernière fois le QR code. Une nouvelle association est nécessaire si l'IP change, si le cookie a été supprimé ou si l'accès est expiré/révoqué. |
| Le GPS ne confirme pas une destination | Vérifier que le signal est LIVE et que le module de navigation est disponible. |
| Les jauges véhicule sont absentes | Vérifier que le build 37 ou supérieur et la sonde native correspondante sont installés, que le jeu est en mode solo et que le personnage se trouve dans un véhicule. Une mesure non disponible n'est pas simulée. |
| Une mise à jour différentielle n'est pas proposée | Le manifeste installé ne correspond peut-être pas à la base du patch. Utiliser le Setup complet proposé. |
| Alerte Windows SmartScreen | Ne pas désactiver les protections. Vérifier la provenance du fichier et son empreinte avant de décider de poursuivre. |

Pour diagnostiquer une installation, les journaux sont notamment disponibles ici :

    %LOCALAPPDATA%\Programs\GTA6LiveMap\app\logs\setup-prerequisites.log
    %LOCALAPPDATA%\Programs\GTA6LiveMap\app\logs\setup-check.log
    %LOCALAPPDATA%\Programs\GTA6LiveMap\app\logs\setup-modules.log

Les journaux des mises à jour sont conservés dans le dossier :

    %LOCALAPPDATA%\GTA6LiveMap\updates

## Versions et nouveautés

La [dernière release publique](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/releases/latest) et le badge de version en tête de page reflètent la version réellement publiée. Les évolutions sont documentées ci-dessous par build ; une évolution peut être disponible dans une version de développement avant sa publication.

| Build | Évolution |
| :--- | :--- |
| **40** | Portraits automatiques Jason/Lucia, changements de tenue et coiffure validés ; choix du launcher et élévation du pare-feu. Setup complet requis. |
| **38** | Icône marcheur et volet véhicule simplifié, sans changement natif par rapport au 37. |
| **37** | Sonde de télémétrie véhicule, catalogue de modèles, carburant, moteur, carrosserie. |
| **36** | Patches différentiels générés automatiquement, choix multi-base. |
| **35** | Installation automatique des prérequis manquants sans confirmation VISE séparée. |
| **34** | Gestionnaire de prérequis et détection VODKA/LARP. |
| **33** | Association mobile persistante et reprise automatique des requêtes. |

Les tests GPS, les mises à jour silencieuses et différentielles ainsi que les premières mesures véhicule ont été réalisés sur le poste de développement. La validation élargie à d'autres PC et runners se poursuit. Le projet reste en bêta, même lorsque la dernière release porte le badge GitHub **Latest**.

## Participer au projet

Les retours de la communauté sont les bienvenus !

[**Ouvrir un ticket de bug ou une suggestion**](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/issues/new)

Pour un rapport de bug utile, préciser :

- Version de GTA VI LIVE MAP, indiquée dans le launcher.
- Runner utilisé et révision exacte (par exemple VODKA ad61e45).
- Version d'Americas Launcher si utilisé, système Windows et carte graphique.
- Navigateur et appareil mobile concernés, le cas échéant.
- Étapes de reproduction, résultat attendu et résultat observé.
- Extrait pertinent des journaux, après suppression des informations personnelles.

Ne jamais joindre de QR code d'association, cookie, clé privée, sauvegarde personnelle ou fichier du jeu.

## Feuille de route

- [x] Carte interactive et atlas local.
- [x] Position LIVE, suivi du personnage et tracé GPS natif.
- [x] GPS bidirectionnel.
- [x] Compagnon Windows et accès mobile.
- [x] Installeur autonome avec gestionnaire de prérequis VISE et détection VODKA/LARP dans les emplacements connus.
- [x] Mises à jour silencieuses et différentielles.
- [x] Reconnexion mobile persistante (validation terrain en cours).
- [x] Télémétrie véhicule et jauges (implémentées à partir du build 37).
- [x] Portraits dynamiques authentiques de Jason et Lucia, générés par le jeu (build 40 ; tenue et coiffure validées sur la configuration de référence).
- [ ] Élargissement de la matrice de compatibilité des runners.
- [ ] Tests sur des configurations et appareils supplémentaires.
- [ ] Synchronisation automatique de la progression du joueur, lorsque les données nécessaires peuvent être lues de manière fiable.
- [ ] Optimisations du suivi, de la navigation et de la stabilité.

Les éléments à venir sont des objectifs de développement, pas des fonctionnalités déjà disponibles.

## Crédits et mentions

**Développement : PhX**

- [GTADB et contributeurs](https://github.com/rolux/gtadb.org) : données cartographiques, CC BY 4.0.
- [Open GTA 6 Map](https://github.com/fbritoferreira/gta6) : catalogue et données cartographiques utilisés, CC BY 4.0.
- [Leaflet](https://leafletjs.com/) : moteur cartographique, licence BSD.
- [VISE](https://github.com/letilav0/VISE) : SDK et noyau officiel 0.4.0 téléchargé depuis la source d'origine si nécessaire, licence MIT du SDK et catalogue de véhicules v0.4.0 (329 entrées).
- Python, Inno Setup et les autres dépendances : crédits et licences de leurs projets respectifs.

Ce dépôt est dédié aux releases et au canal de mises à jour. Le code source du compagnon est maintenu dans un dépôt distinct.

GTA VI LIVE MAP est un projet communautaire **non officiel**, indépendant de Rockstar Games et de Take-Two Interactive. Il n'est ni affilié, ni approuvé, ni sponsorisé par ces sociétés. Les marques et ressources de tiers restent la propriété de leurs titulaires ; leurs droits ne sont pas transférés par la publication de ce compagnon.

---

<div align="center">

**GTA VI LIVE MAP · PhX**

[Releases](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/releases) · [Issues](https://github.com/BobbySunshine/GTA6-LIVE-MAP-Releases/issues)

</div>
