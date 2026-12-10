<p align="center">
  <img src="docs/banner.svg" alt="DekuLeaf" width="100%">
</p>

<p align="center">
  <a href="https://github.com/lepauleond-eng/dekuleaf-maj/releases/latest"><img alt="Derniere version" src="https://img.shields.io/github/v/release/lepauleond-eng/dekuleaf-maj?label=version&color=2e9e4f"></a>
  <img alt="Android" src="https://img.shields.io/badge/Android-arm64%20%7C%20x86__64-3ddc84?logo=android&logoColor=white">
  <img alt="ChromeOS" src="https://img.shields.io/badge/ChromeOS-Chromebook-4285f4?logo=googlechrome&logoColor=white">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-launcher-0078d4?logo=windows&logoColor=white">
  <img alt="Joueurs" src="https://img.shields.io/badge/joueurs-2%20en%20ligne-f2a900">
  <img alt="Projet perso" src="https://img.shields.io/badge/projet-perso%20%26%20non%20officiel-lightgrey">
</p>

# DekuLeaf

**DekuLeaf** est l'appli Android de **WW-Online**, un projet perso qui permet de jouer a *The Legend of Zelda: The Wind Waker* **a deux, en ligne** : chacun voit l'autre naviguer, se battre et avancer dans l'histoire en temps reel.

Ce depot sert a **distribuer WW-Online** : la version **Windows** et l'appli **DekuLeaf** (APK + scripts d'installation pour Chromebook), avec leurs mises a jour. Il ne contient **rien du jeu original** : ni ISO, ni fichiers de Nintendo.

> [!NOTE]
> Projet de fan, non officiel, sans lien avec Nintendo, a usage prive. Il faut posseder sa propre copie du jeu (version US, `GZLE01`).

## Telecharger

Choisis ta plateforme (toujours la derniere version) :

| Plateforme | Telechargement | Installation |
|---|---|---|
| 🪟 **Windows** (PC 64 bits) | [`WW-Online-win-x64.zip`](https://github.com/lepauleond-eng/dekuleaf-maj/releases/latest/download/WW-Online-win-x64.zip) | [Jouer sur Windows](#jouer-sur-windows) |
| 🤖 **Android** (telephone) | [`DekuLeaf.apk`](https://github.com/lepauleond-eng/dekuleaf-maj/releases/latest/download/DekuLeaf.apk) | [Sur un telephone](#sur-un-telephone-android) |
| 💻 **Chromebook** | [`DekuLeaf.apk`](https://github.com/lepauleond-eng/dekuleaf-maj/releases/latest/download/DekuLeaf.apk) + [`installer-dekuleaf.sh`](https://github.com/lepauleond-eng/dekuleaf-maj/releases/latest/download/installer-dekuleaf.sh) | [Sur un Chromebook](#sur-un-chromebook) |

Les joueurs Windows, Android et Chromebook peuvent jouer ensemble dans la meme salle.

---

## Sommaire

- [Ce que fait WW-Online](#ce-que-fait-ww-online)
- [Comment ca marche](#comment-ca-marche)
- [Telecharger](#telecharger)
- [Jouer sur Windows](#jouer-sur-windows)
- [Installer DekuLeaf](#installer-dekuleaf)
- [Mettre a jour](#mettre-a-jour)
- [Commandes utiles en jeu](#commandes-utiles-en-jeu)
- [En cas de souci](#en-cas-de-souci)
- [Feuille de route](#feuille-de-route)
- [Contenu de ce depot](#contenu-de-ce-depot)

---

## Ce que fait WW-Online

| | |
|---|---|
| 🧝 **Joueurs distants** | L'autre joueur apparait dans votre monde, avec son nom au-dessus de la tete. |
| ⛵ **Bateaux** | Chacun voit le bateau de l'autre sur la Grande Mer. |
| 🌍 **Monde partage** | Une partie de la progression et de l'etat du monde est synchronisee. |
| ⚔️ **PVP** | On peut aussi s'affronter. |
| 🎬 **Cinematiques partagees** | Une scene d'histoire lancee par l'un se lance chez l'autre s'il est dans la meme zone (on peut la passer). |
| 🏷️ **Etiquettes** | Pendant une scene ou un dialogue, l'autre joueur affiche « Nom (cinematique) ». |
| 💾 **Sauvegarde auto** | Toutes les 5 minutes de jeu, hors scenes et menus. |
| 🆘 **Touche de secours** | Debloque une scene coincee (voir plus bas). |
| ⚡ **Mouvements fluides** | 30 positions par seconde envoyees a l'autre joueur. |
| 📨 **Envoi des journaux** | Un bouton « Send logs » envoie les journaux a l'hote pour corriger les bugs. |

## Comment ca marche

```mermaid
flowchart LR
    subgraph PC["PC Windows (hote)"]
        L["Launcher WW-Online<br/>(.NET Avalonia)"]
        S["Serveur WW-Online<br/>port 6969"]
        G1["Jeu natif Seaborne<br/>(tww.dll)"]
        L --> G1
        L -- "Host a room" --> S
    end
    subgraph AND["Android / Chromebook"]
        D["DekuLeaf<br/>(launcher + jeu, libtww.so)"]
    end
    G1 <-- "SignalR<br/>positions, monde, scenes" --> S
    D <-- "SignalR" --> S
    GH["GitHub Releases<br/>(ce depot)"] -- "mises a jour APK" --> D
    S -. "/updates (secours)" .-> D
```

- **Seaborne** : portage natif du jeu (moteur Aurora : Dawn/WebGPU + SDL3), compile en `tww.dll` pour Windows et `libtww.so` pour Android.
- **Mod WW-Online** : ajoute les joueurs distants, les bateaux, le monde partage, le PVP et les cinematiques partagees.
- **Launcher** : lance le jeu, gere la salle, les joueurs, les reglages et les mises a jour.
- **Serveur** : heberge depuis le launcher avec « Host a room ».
- **DekuLeaf** : launcher + jeu reunis dans un APK, pour ARM64 (telephones) et x86_64 (Chromebooks Intel).

## Jouer sur Windows

1. Telecharge [`WW-Online-win-x64.zip`](https://github.com/lepauleond-eng/dekuleaf-maj/releases/latest/download/WW-Online-win-x64.zip) (environ 113 Mo).
2. Clic droit sur le zip > **Extraire tout**, dans un dossier de ton choix (pas besoin d'installer .NET : tout est inclus).
3. Double-clic sur **`WW-Online\WWOnline.Client.exe`**. Si Windows affiche « Windows a protege votre ordinateur », clique sur **Informations complementaires** puis **Executer quand meme** (l'appli n'est pas signee).
4. Au premier lancement, l'assistant demande **ton image disque** du jeu (GameCube, USA, `GZLE01`), faite a partir de ton propre disque. Elle n'est pas fournie ici.
5. Pour jouer : rejoins la salle de l'hote avec son invitation, ou clique sur **Host a room** pour heberger (port 6969).

Mettre a jour : retelecharge le zip de la [derniere version](https://github.com/lepauleond-eng/dekuleaf-maj/releases/latest), puis extrais-le a la place de l'ancien dossier.

Reglages du jeu (graphismes, touches, manette) : `F1` en jeu, ou les reglages du launcher.

## Installer DekuLeaf

### Sur un telephone Android

1. Telecharge [`DekuLeaf.apk`](https://github.com/lepauleond-eng/dekuleaf-maj/releases/latest/download/DekuLeaf.apk).
2. Ouvre-le et autorise l'installation depuis cette source.

### Sur un Chromebook

1. Active **Linux** : *Parametres > Avance > Developpeurs > Environnement de developpement Linux*.
2. Active **ADB** : *Parametres > Linux > Developper des applications Android > Activer le debogage ADB* (le Chromebook redemarre).
3. Telecharge [`DekuLeaf.apk`](https://github.com/lepauleond-eng/dekuleaf-maj/releases/latest/download/DekuLeaf.apk) et [`installer-dekuleaf.sh`](https://github.com/lepauleond-eng/dekuleaf-maj/releases/latest/download/installer-dekuleaf.sh), puis mets-les **ensemble** dans un dossier `DekuLeaf-Chromebook` de *Fichiers Linux*.
4. Dans le **Terminal** :
   ```bash
   bash DekuLeaf-Chromebook/installer-dekuleaf.sh
   ```
5. Si une fenetre « Autoriser le debogage USB ? » s'ouvre, coche **Toujours autoriser** puis **OK**.

Le script installe aussi une appli **« Mettre a jour DekuLeaf »** (dossier *Applications Linux*).

## Mettre a jour

- **Chromebook** : clique sur **« Mettre a jour DekuLeaf »**. Le script prend la derniere version publiee ici, et si GitHub ne repond pas, celle du serveur de l'hote (il doit avoir lance WW-Online et « Host a room »).
- **Telephone** : retelecharge l'APK de la [derniere version](https://github.com/lepauleond-eng/dekuleaf-maj/releases/latest).

Chaque version publie `android.json` (numero de version, architectures, date de compilation).

## Commandes utiles en jeu

| Action | Manette | Clavier |
|---|---|---|
| Passer une cinematique partagee | `L` + `R` + croix bas, 1 s | `Q` + `E` + `2` |
| Debloquer une scene coincee (apres 5 s) | `L` + `R` + croix bas, 2 s | |
| Pause Android (Launcher / Quitter / Continuer) | Retour | `Echap` |

La touche de secours fait d'abord avancer les personnages bloques ; une deuxieme pression arrete la scene.

## En cas de souci

- **L'installation echoue** sur Chromebook : verifie que le debogage ADB est active, relance le script et envoie une capture du message a l'hote.
- **Un plantage ou un bug** : dans le launcher, utilise **« Send logs »**. Les journaux arrivent directement chez l'hote.
- **Scene bloquee** : utilise la touche de secours ci-dessus.

## Feuille de route

- [x] Jeu a deux en ligne (joueurs, bateaux, monde partage, PVP)
- [x] Cinematiques partagees et touche de secours
- [x] Sauvegarde automatique
- [x] Mises a jour a distance de DekuLeaf
- [ ] Ennemis plus coriaces a deux
- [ ] Menu facon Wind Waker
- [ ] Pack de textures HD sur Windows
- [ ] Mouvements encore plus fluides
- [ ] Version europeenne du jeu

## Contenu de ce depot

| Fichier (dans chaque [version](https://github.com/lepauleond-eng/dekuleaf-maj/releases)) | Role |
|---|---|
| `WW-Online-win-x64.zip` | La version Windows portable (launcher + jeu natif + serveur), sans fichier du jeu |
| `DekuLeaf.apk` | L'appli (launcher + jeu), ARM64 et x86_64 |
| `installer-dekuleaf.sh` | Installe l'APK sur un Chromebook via ADB et cree l'icone de mise a jour |
| `maj-dekuleaf.sh` | Telecharge la derniere version (GitHub, sinon le serveur de l'hote) et l'installe |
| `android.json` | Infos de la version publiee |

---

<sub>The Legend of Zelda et The Wind Waker sont des marques de Nintendo. Ce projet de fan n'est ni affilie a Nintendo ni approuve par Nintendo, et ne distribue aucun contenu du jeu.</sub>
