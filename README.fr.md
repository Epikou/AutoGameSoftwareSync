<p align="center">
  <img src="media/banner-fr.svg" alt="AutoGameSoftwareSync : ne perds plus jamais rien. Une sauvegarde va d'un PC fixe à ton coffre, puis vers un portable et une console portable. Protégé, synchronisé, partout." width="100%">
</p>

[English](README.md) | **Français** | [Русский](README.ru.md) | [Español](README.es.md) | [中文](README.zh.md)

<p align="center">
  <img src="media/stair-fr.gif" alt="Ton programme et ses données, puis on surveille, puis on synchronise, puis à l'abri !" width="720">
</p>

Tes sauvegardes et réglages de jeux et de logiciels, protégés et synchronisés entre tous tes appareils : PC fixe, portable, console portable (Legion Go S, Steam Deck...). Tu reprends ta partie là où tu l'as laissée, tu retrouves tes configurations logicielles où que tu sois. Tout passe par **ton coffre** : n'importe quel dossier partagé que tes appareils voient tous (Google Drive, OneDrive, Dropbox, Nextcloud, Syncthing, un NAS, une clé USB...). Gratuit et open source (GPL-3.0), Windows et Linux.

[**Télécharger la dernière version**](https://github.com/Epikou/AutoGameSoftwareSync/releases/latest) · [**Rejoindre le Discord**](https://discord.gg/W8YXUJAK4e) · [Soutenir le projet sur Ko-fi](https://ko-fi.com/catconsult)

## Comment ça marche

<p align="center">
  <img src="media/how-it-works-fr.svg" alt="Schéma : le PC fixe et la console portable copient chacun dans ton coffre et en récupèrent la dernière version. Le coffre garde toutes les versions de tous les appareils, rien n'est jamais écrasé. Remonter le temps permet d'en remettre une." width="100%">
</p>

1. L'appli tourne sur chacun de tes appareils et surveille les jeux et logiciels que tu protèges.
2. Quand tu arrêtes de jouer, une copie part dans **ton coffre**. Chaque copie est une **nouvelle version** : rien n'est jamais écrasé.
3. Sur tes autres appareils, la version la plus récente est remise toute seule : tu reprends là où tu t'étais arrêté.
4. Toutes les versions restent dans le coffre : **remonte le temps** quand tu veux.

## Fonctions clés

### Tout d'un coup d'œil

Une tuile par jeu, logiciel ou dossier, avec son état (« À l'abri · il y a 2 min », « Copie… 64 % », « Nouvelle version de Handheld ») et où il est à jour parmi tes appareils.

<p align="center">
  <img src="media/sync-fr.gif" alt="Accueil : la tuile Hades affiche « Nouvelle version de Handheld », la copie est remise, puis la tuile passe à « À jour sur 2 appareils »." width="100%">
</p>

### Remonter le temps

Une frise jour par jour de toutes les versions de tous tes appareils. Tu remets la version d'hier en un clic, et tu **annules** si tu changes d'avis : une copie de sécurité est toujours faite avant.

<p align="center">
  <img src="media/time-travel-fr.gif" alt="Remonter le temps : choisir sur la frise la version d'hier de la console portable, la remettre, puis le bouton Annuler apparaît." width="100%">
</p>

### Il repère tes jeux quand tu joues

Lance un jeu : l'appli le reconnaît et propose de le protéger. Un clic sur **Synchronise-le !** et il rejoint ton accueil. Tes outils en ligne de commande ne sont jamais proposés.

<p align="center">
  <img src="media/detect-fr.gif" alt="Une carte apparaît : « Hé ! On a repéré Stardew Valley ». Un clic sur Synchronise-le ! ajoute sa tuile à l'accueil." width="100%">
</p>

### Un premier lancement qui configure vraiment

6 étapes courtes (langue, coffre, cet appareil, scan, autre chose, première copie), puis tout se fait tout seul.

<p align="center">
  <img src="media/first-launch-fr.gif" alt="Premier lancement en accéléré : langue, coffre, nom et couleur de l'appareil, scan, autre chose, première copie : tout est à l'abri." width="100%">
</p>

### Nouveau PC : tout récupérer

Choisis ton ancien appareil, vérifie, récupère. Fonctionne avec un autre nom d'utilisateur et de Windows vers Linux ; un jeu pas encore installé est récupéré dès qu'il apparaît.

<p align="center">
  <img src="media/new-pc-fr.gif" alt="Nouveau PC en accéléré : choisir l'ancien appareil, vérifier la liste, récupérer, puis le bilan de ce qui reste à installer." width="100%">
</p>

### Et aussi

- **Ton coffre est trouvé tout seul** : Google Drive, OneDrive, Dropbox, iCloud, MEGA, pCloud, Nextcloud, Syncthing, disques réseau et USB. Un coffre que tu utilises déjà (sur un autre appareil, ou avec une ancienne version) est proposé en premier.
- **Scan du PC** : tes jeux (Steam, Epic, GOG, Xbox, Ubisoft, EA, itch, émulateurs), tes logiciels, tes dossiers perso et tes raccourcis Windows. Ce qui est sûr est coché, le reste est proposé ; les outils de développement et les programmes du système ne sont jamais proposés.
- **Mises à jour automatiques et vérifiées** : signées par l'auteur, installées au moment calme, et l'ancienne version revient toute seule si quelque chose se passe mal.
- **Simple par défaut, expert si tu veux** : des mots simples et 6 cartes de réglages ; le mode expert garde toutes les options techniques.
- Ne perd jamais de données : chaque copie est un nouveau dossier, les anciennes versions sont gardées, rien n'est jamais écrasé dans ton coffre.
- Navigation complète à la manette, grand format pour les consoles portables, thèmes sombre et clair. Langues : English, Français, Русский, Español, 中文.

## Captures d'écran

| | |
|---|---|
| ![Accueil](screenshots/fr/home.png) | ![Thème clair](screenshots/fr/home-light.png) |
| ![Remonter le temps](screenshots/fr/time-travel.png) | ![Fiche d'un élément](screenshots/fr/item.png) |
| ![Ton coffre](screenshots/fr/vault.png) | ![Premier lancement](screenshots/fr/first-launch.png) |
| ![Nouveau PC](screenshots/fr/new-pc.png) | ![Réglages](screenshots/fr/settings.png) |
| ![Grand format](screenshots/fr/big-screen.png) | |

## Utilisation

Sous Windows, tu peux aussi l'installer avec winget, puis le lancer en tapant `agss` dans un nouveau terminal :

```powershell
winget install Epikou.AutoGameSoftwareSync
```

Ou l'installer à la main :

1. Télécharge l'archive depuis la page [Releases](https://github.com/Epikou/AutoGameSoftwareSync/releases/latest), décompresse-la et place `AutoGameSoftwareSync.exe` dans un dossier permanent (par exemple `C:\Tools\AutoGameSoftwareSync`).
2. Lance-le. Le premier lancement te guide en 6 étapes : la langue, ton coffre, cet appareil, le scan de ton PC, autre chose, et la première copie.
3. Sur tes autres appareils, installe-le de la même façon et choisis le **même coffre** : tes éléments sont retrouvés et remis.

Si ton coffre est sur Google Drive, passe Drive en *Mettre en miroir les fichiers* (ou rends le dossier *disponible hors connexion*), sinon les lectures peuvent être très lentes. L'appli te le signale quand elle détecte le mode « à la demande ».

## Mise à jour depuis la 1.3.x

La 2.0.0 est la première version avec la mise à jour automatique : **installe-la à la main une fois**. Ferme l'ancienne version et remplace `AutoGameSoftwareSync.exe` par le nouveau, dans le même dossier. Tes réglages, tes éléments et ton coffre sont gardés tels quels ; le premier lancement montre « Quoi de neuf en 2.0 » et ne te demande que ce qui est nouveau. Une copie manuelle de ton coffre avant la mise à jour est toujours une bonne idée. Ensuite, les mises à jour se font toutes seules (Réglages > Mises à jour : Automatique / Me demander / Jamais).

## Extension Playnite

Tu utilises Playnite ? L'extension gratuite affiche sur la fiche de chaque jeu son état de protection, la date de la dernière synchro et l'appareil d'où elle vient, avec sa couleur. Elle marche en plein écran avec les thèmes les plus utilisés (Solaris, ReskinPS5, PS5ish…). Elle lit l'état de tes sauvegardes et, avec AutoGameSoftwareSync 2.0.3 ou plus récent, lui transmet la liste de tes jeux Playnite installés pour que l'appli te propose ceux qui ne sont pas encore protégés. Elle ne touche jamais à tes sauvegardes.

<p align="center"><img src="https://raw.githubusercontent.com/Epikou/AutoGameSoftwareSync-Playnite/main/screenshots/solaris-badge.png" width="720" alt="Badge AutoGameSoftwareSync dans le thème Solaris"></p>

**[Télécharger l'extension Playnite](https://github.com/Epikou/AutoGameSoftwareSync-Playnite/releases/latest)** · [En savoir plus](https://github.com/Epikou/AutoGameSoftwareSync-Playnite)

## Consoles portables Android (préversion)

Préversion 0.1.0 pour consoles portables Android (Retroid, AYN Odin, Ayaneo...), Android 11 ou plus récent, au tactile et à la manette intégrée : tes sauvegardes d'émulateurs (RetroArch, PPSSPP, DuckStation, NetherSX2...) et tes dossiers perso, partagés avec ton PC par le même coffre. Le coffre est un dossier tenu à jour par une autre appli (Syncthing conseillé). La synchro se fait à l'ouverture de l'appli ou avec le bouton Synchroniser ; rien ne tourne en arrière-plan, et une version d'un autre appareil n'est remise qu'après ton accord. Pas encore essayée sur une vraie console : tes retours sont les bienvenus.

**[Télécharger la préversion Android (APK)](https://github.com/Epikou/AutoGameSoftwareSync/releases/tag/android-v0.1.0)** · [Guide](docs/ANDROID.md) (en français)

## Linux / SteamOS

Une version Linux (x86_64) est aussi disponible : SteamOS (Steam Deck, Legion Go S...), Bazzite et Ubuntu. Télécharge `AutoGameSoftwareSync-vX.Y.Z-linux-x86_64.tar.gz` depuis la page [Releases](https://github.com/Epikou/AutoGameSoftwareSync/releases/latest), extrais-la et lance `install-linux.sh` (aucun droit administrateur nécessaire). Les copies sont entièrement compatibles avec la version Windows grâce au même coffre, y compris les jeux Windows lancés avec Proton. Guide d'installation : [docs/LINUX.md](docs/LINUX.md).

![Linux](screenshots/fr/linux.png)

## Alerte Windows SmartScreen

Le programme n'est pas encore signé. Au premier lancement, Windows peut afficher « Windows a protégé votre PC ». Clique sur **Informations complémentaires**, puis **Exécuter quand même**. Cette alerte s'estompe avec le nombre d'utilisateurs.

## Confidentialité

- Tes sauvegardes et réglages vont uniquement dans le coffre que tu choisis.
- **Statistiques d'usage facultatives**, seulement si tu cliques sur « Oui, j'aide » (question au premier lancement et après une mise à jour) : au plus une fois par jour, version, système, langue, fonctions utilisées, erreurs par catégorie, tranches, et les noms des titres connus que tu protèges (base intégrée et profils), avec un identifiant aléatoire renouvelé tous les 13 mois. Jamais : les noms que tu tapes, les fichiers, les chemins, le nom de l'appareil ; l'adresse IP n'est pas conservée. Gardées 90 jours, hébergées chez Cloudflare. Désactivation, « Voir ce qui est envoyé » et « Effacer mes données » dans **Réglages > Données d'usage**.
- Pour un programme inconnu, l'appli peut lancer une recherche web anonyme avec son nom. Elle demande aussi à GitHub si une mise à jour existe et, par défaut, l'installe automatiquement après avoir vérifié la signature de l'auteur (Réglages > Mises à jour : Automatique / Me demander / Jamais).
- Détails : [PRIVACY.md](PRIVACY.md).

## Sécurité

Fais une copie manuelle de tes sauvegardes avant la première utilisation. Le programme est fourni tel quel, sans garantie (voir [TERMS.md](TERMS.md)).

## Limite connue

Le programme ne peut pas remettre une sauvegarde *avant* le démarrage d'un jeu lancé hors d'un lanceur intégré.

## À propos de ce projet

AutoGameSoftwareSync est **vibecodé** : je vibe donc je code. J'exerce en tant qu'ingénieur infrastructure réseau et je suis passionné de jeux et d'informatique depuis plus de 40 ans ❤️

Il est fait avec passion plutôt que par une grosse équipe : attends-toi à quelques aspérités (et à un bug de temps en temps qui me fait lever les yeux au ciel). Toute aide, suggestion, signalement de bug ou idée est la bienvenue : ouvre une [issue](https://github.com/Epikou/AutoGameSoftwareSync/issues). Merci d'être là !

## Assistance

Questions, aide et nouveautés : rejoins le [Discord](https://discord.gg/W8YXUJAK4e). Bugs et idées : ouvre une [issue](https://github.com/Epikou/AutoGameSoftwareSync/issues). Si le projet te plaît, tu peux [nous offrir un café](https://ko-fi.com/catconsult).
