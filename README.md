# Fulgur — gestionnaire de téléchargements gratuit (Windows et Android)

Fulgur accélère, reprend et organise vos téléchargements. Il est **gratuit**, **en français**,
**sans compte, sans abonnement et sans publicité**, et il fonctionne **entièrement sur votre
appareil**.

**[⬇ Télécharger la dernière version](https://github.com/triskel1990/fulgur/releases/latest)**

## Pourquoi Fulgur ?

Les gestionnaires de téléchargements les plus connus, comme Internet Download Manager (IDM), sont
des logiciels commerciaux : après une période d'essai, il faut acheter une licence, et ils ne
fonctionnent que sous Windows. Fulgur répond au même besoin — télécharger plus vite, reprendre un
téléchargement interrompu, récupérer les fichiers et les vidéos depuis le navigateur — sans rien
payer, et il existe aussi pour les téléphones Android.

| | Fulgur | Internet Download Manager |
|---|---|---|
| Prix | Gratuit | Payant (licence après la période d'essai) |
| Plateformes | Windows 10/11 et Android 8+ | Windows |
| Compte, abonnement, publicité | Aucun | — |
| Langue | Français | Plusieurs langues |

> Fulgur est un projet indépendant. Il n'est ni affilié à Internet Download Manager ni approuvé par
> son éditeur, et il ne contient aucun code ni aucune ressource de ce logiciel. « Internet Download
> Manager » est une marque de son propriétaire, citée ici uniquement à titre de comparaison.

## Ce que fait Fulgur

### Sur Windows
- Téléchargements **HTTP, HTTPS et FTP en plusieurs connexions** : le fichier est découpé en
  segments téléchargés en même temps.
- **Reprise** après une coupure, une pause ou un redémarrage, sans tout recommencer.
- **File d'attente**, priorités, limite de vitesse, planificateur (télécharger la nuit).
- **Intégration aux navigateurs** Chrome, Edge, Brave et Firefox : Fulgur prend en charge les
  téléchargements du navigateur, avec le choix du nom et du dossier.
- **Vidéos** : fichiers MP4/WebM et streaming non protégé (HLS, DASH), avec choix de la qualité.
- **YouTube** : une vidéo à la fois, choix de la qualité ou audio seul. Le moteur YouTube se met
  à jour tout seul au démarrage, sans attendre une nouvelle version de Fulgur.
- **Torrents** : fichiers `.torrent` et liens magnet, avec choix des fichiers.
- Rangement automatique par type (Vidéos, Musique, Documents, Archives…).

### Sur Android
- Les mêmes téléchargements accélérés avec reprise, et les torrents.
- **YouTube** jusqu'en 1080p, ou audio seul.
- **Navigateur intégré** pour TikTok, Facebook et d'autres sites : un bouton « Télécharger »
  apparaît quand une vidéo est détectée.
- **Bulle flottante** par-dessus YouTube et TikTok, pour télécharger la vidéo regardée.
- Téléchargement en arrière-plan avec notification ; fichiers dans `Téléchargements/Fulgur`.

## Installation

### Windows
1. Téléchargez le fichier `Fulgur-…-windows.zip` de la
   [dernière version](https://github.com/triskel1990/fulgur/releases/latest).
2. Décompressez-le où vous voulez.
3. Lancez `Fulgur.exe`. Rien d'autre à installer, aucun droit administrateur.

### Android
1. Téléchargez le fichier `Fulgur-…-android.apk` de la
   [dernière version](https://github.com/triskel1990/fulgur/releases/latest).
2. Ouvrez-le et autorisez l'installation depuis cette source.
3. Fulgur n'est pas sur le Play Store : Android (Play Protect) peut afficher un avertissement.
   C'est normal pour une application installée directement.

### Mises à jour
Fulgur vérifie au démarrage si une version plus récente est publiée ici et propose de
l'installer. Sur Android, c'est le système qui demande la confirmation finale.
Sur Windows, le moteur YouTube (yt-dlp) se met en plus à jour seul à chaque démarrage, avec sa
propre vérification des fichiers.

## Limites à connaître
- Projet jeune, développé par une seule personne : des défauts sont possibles.
- Pas de vidéos protégées (DRM, Netflix, Disney+, Prime Video…), pas de directs.
- YouTube : pas de playlists, pas de vidéos privées ou réservées aux adultes ou aux membres.
- TikTok, Facebook, Instagram : selon les changements de ces sites, la détection des vidéos peut
  cesser de fonctionner d'une version à l'autre.
- Sur Android, la copie automatique du lien par la bulle demande l'autorisation « Accessibilité »,
  limitée à YouTube, TikTok, Facebook et Instagram.

## Vie privée
Fulgur n'a pas de serveur : il ne collecte rien et n'envoie aucune donnée à son auteur. Ses seules
connexions sont vos téléchargements, la vérification des mises à jour sur cette page GitHub et,
sur Windows, celle du moteur YouTube sur la page GitHub de yt-dlp.

## Usage responsable
Téléchargez uniquement des contenus dont vous détenez les droits ou dont la licence l'autorise, et
respectez les conditions d'utilisation des sites.

## Composants tiers
Fulgur s'appuie sur des logiciels libres, livrés avec leurs licences : .NET (MIT), FFmpeg (LGPL,
<https://ffmpeg.org>), yt-dlp (Unlicense), MonoTorrent (MIT) et YoutubeExplode (MIT).

## Licence
Fulgur est distribué gratuitement sous licence MIT. © 2026 The king 3.
