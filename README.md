<p align="center"><b>Français</b> · <a href="README.en.md">English</a></p>

<p align="center"><a href="https://ko-fi.com/mortyfly"><img src="https://img.shields.io/badge/Ko--fi-soutenir%20Declic-FF5E5B?logo=ko-fi&logoColor=white" alt="Soutenir Declic sur Ko-fi"></a></p>

<p align="center"><img src="images/fr/01-accueil.png" alt="Declic : le PC à portée de clic" width="100%"></p>

# Declic

**Raccourcis, télécommande et automatisations pour Windows, avec le téléphone en renfort.**

Declic réunit dans une seule appli légère ce qui demande d'habitude plusieurs
outils : des raccourcis à composer sans code, une télécommande sur iPhone,
iPad ou Android, une recherche au clavier, un presse-papier partagé avec le
téléphone et des automatisations qui se lancent toutes seules.

<p align="center">
  <a href="https://github.com/Mortyfly/declic-versions/releases/latest/download/Declic.exe"><b>⬇ Télécharger Declic pour Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Mortyfly/declic-versions/releases/latest">Notes de version</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Mortyfly/declic">Code source (GPL v3)</a>
</p>

<p align="center">
  <a href="https://declic.run/"><img src="video/apercu-fr.jpg" alt="Video" width="100%"></a><br>
  <sub>▶ Présentation en vidéo (78 s) : <a href="https://declic.run/">le site de Declic</a></sub>
</p>

> Declic est en **bêta**. Aucun compte, aucune inscription, aucune publicité.

---

## Le téléphone devient une télécommande

Des touches et des écrans vivants : musique en cours, scènes OBS, volume,
performances du PC. Rien à installer sur le téléphone : un QR code à viser,
et la page s'ouvre. Les pages se composent librement, et une tablette passe
en plein écran.

<img src="images/fr/02-telecommande.png" alt="Télécommande sur téléphone et tablette" width="100%">

## Des raccourcis, sans code

Empiler quelques étapes (fermer une appli, afficher une notification,
patienter, lancer la musique…) puis tout déclencher d'un clic, d'un
raccourci clavier ou depuis le téléphone. Près de 150 modèles prêts à
l'emploi servent de point de départ.

<img src="images/fr/03-raccourcis.png" alt="Éditeur de raccourcis" width="100%">

## Tout lancer au clavier

**Ctrl + Alt + Espace**, quelques lettres, Entrée : raccourcis, applis,
fichiers, calculs et recherche web, depuis n'importe où dans Windows.

<img src="images/fr/04-recherche.png" alt="Recherche au clavier" width="100%">

## PC et téléphone, main dans la main

Presse-papier partagé avec historique, photos et fichiers dans les deux sens,
documents photographiés qui arrivent en PDF sur le PC. Tout passe par le
Wi-Fi de la maison, sans câble ni serveur extérieur.

<img src="images/fr/05-pc-telephone.png" alt="Presse-papier et envoi de fichiers" width="100%">

## Branché sur les applis

OBS, Discord, Steam, Home Assistant, Philips Hue et d'autres, pilotés depuis
les raccourcis et le téléphone. Chaque connexion s'active seulement au besoin,
et de nouvelles connexions peuvent s'importer.

<img src="images/fr/06-connexions.png" alt="Connexions aux applis" width="100%">

## Ça tourne tout seul

Casque branché, heure précise, jeu ouvert, chargeur débranché, fichier qui
arrive : le bon raccourci part tout seul. Rien ne se lance sans avoir été
activé, et un journal garde la trace de ce qui s'est passé.

<img src="images/fr/07-automatisations.png" alt="Automatisations" width="100%">

## Puissant, jamais encombrant

Seuls les modules utiles s'affichent : un profil au choix au premier
lancement (L'essentiel, Jeu et stream, Bureau et études, Tout), à ajuster
ensuite à tout moment. Rien n'est supprimé sans accord : corbeille de
30 jours et annulation. Et Clic, la mascotte, se balade dans l'appli
(ou se coupe d'un réglage).

<img src="images/fr/08-a-la-carte.png" alt="Galerie de modèles et profils" width="100%">

---

## Installer

1. [Télécharger `Declic.exe`](https://github.com/Mortyfly/declic-versions/releases/latest/download/Declic.exe)
   et le ranger dans un dossier fixe (par exemple `Documents\Declic`).
2. Double-cliquer dessus. Le fichier n'étant pas encore signé, Windows
   affiche un avertissement : « Informations complémentaires » ›
   « Exécuter quand même ».
3. Le pare-feu demande l'accès au réseau : cocher « Réseaux privés » (c'est
   ce qui permet au téléphone de joindre le PC).
4. L'assistant de démarrage propose un profil et relie le téléphone par
   QR code.

Les mises à jour s'installent ensuite depuis l'appli, en un clic
(Réglages › Mises à jour). L'empreinte SHA-256 de chaque version est publiée
à côté de l'exe.

**Configuration** : Windows 10 ou 11. Téléphone : iPhone, iPad ou Android,
sur le même Wi-Fi que le PC. Interface en français et en anglais (langue de
Windows, modifiable dans les réglages).

## Vie privée

Aucun compte, aucune statistique d'usage, aucun traceur. Raccourcis et
réglages restent sur le PC ; le téléphone se connecte directement au PC sur
le réseau local. Détails : [politique de confidentialité](CONFIDENTIALITE.md).

## Créer et partager

- **Raccourcis** : chacun s'exporte en fichier `.declic`, qui s'installe par
  glisser-déposer sur Declic.
- **Connexions** : une appli avec une API se pilote avec un simple fichier
  JSON (`.declicplugin`), sans programme. Guide :
  [créer une connexion](https://github.com/Mortyfly/declic/blob/main/src/web/dev/CONNEXIONS.md).
- **Forum** : partages, idées et questions sur
  [les Discussions](https://github.com/Mortyfly/declic-versions/discussions).
  Les bugs restent dans les [Issues](https://github.com/Mortyfly/declic-versions/issues).

## Dire merci

Declic est gratuit et le restera. S'il rend service, [un café sur
Ko-fi](https://ko-fi.com/mortyfly), du montant de son choix, est une façon de
dire merci.

## Code signing policy

Free code signing provided by SignPath.io, certificate by SignPath
Foundation (en cours de mise en place). Rôles, compilation et vie privée :
[code signing policy](CODE_SIGNING_POLICY.md) (en anglais).

---

<sub>Declic est édité par MortyFly. Ce dépôt héberge les versions publiées et le site ; le code source est dans <a href="https://github.com/Mortyfly/declic">Mortyfly/declic</a> (GPL v3) ;
les noms et logos d'applications tierces appartiennent à leurs propriétaires.</sub>
