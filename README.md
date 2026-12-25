# LLM Launcher

Versions publiées de LLM Launcher, lanceur pour Windows et Linux qui fait tourner un modèle de langage
en local (llama.cpp, NInfer et autres moteurs) et y branche un harnais de code.

![Écran d'accueil : configuration du modèle à gauche, prévision de VRAM et de vitesse à droite](images/accueil.png)

## Aperçu

### Choisir un modèle

Les modèles installés et ceux du catalogue, avec, pour chaque quantification, sa taille et la vitesse estimée sur la machine.

![Écran des modèles : liste des modèles à gauche, quantifications du modèle choisi à droite](images/modeles.png)

### Trouver le moteur le plus rapide

Le banc lance chaque moteur tour à tour sur la machine, mesure la lecture et la génération, puis classe les résultats.

| Réglages | En cours | Résultat |
| --- | --- | --- |
| [![Réglages du banc complet : moteurs, variantes et seuils de vitesse](images/banc-reglages.png)](images/banc-reglages.png) | [![Banc en cours : avancement et essais déjà faits](images/banc-en-cours.png)](images/banc-en-cours.png) | [![Résultat du banc : podium des moteurs avec leurs vitesses](images/banc-resultat.png)](images/banc-resultat.png) |

### Suivre le modèle pendant qu'il tourne

Vitesses, contexte, puissance, énergie, coût et VRAM en direct. Le harnais de code s'ouvre depuis la barre du bas.

![Écran du serveur démarré : vitesses, graphiques d'activité, énergie et occupation de la VRAM](images/serveur.png)

### Historique et paramètres

| Historique des sessions | Paramètres |
| --- | --- |
| [![Historique : tokens, vitesses, énergie et coût de chaque session](images/historique.png)](images/historique.png) | [![Paramètres de l'application : version installée et mises à jour](images/parametres.png)](images/parametres.png) |

## Installer

Les programmes sont sur la page des [publications](https://github.com/Oumbra/llm-launcher-releases/releases/latest). L'application est la même sous Windows et sous Linux. Il faut une carte NVIDIA et son pilote propriétaire récent, sur un processeur x86_64.

### Windows 10 et 11

1. Télécharger `LLM-Launcher_<version>.exe` et le ranger dans un dossier à soi.
2. Le lancer. L'exe n'est pas signé : si SmartScreen affiche « Windows a protégé votre ordinateur », choisir « Informations complémentaires », puis « Exécuter quand même ».

### Linux, toutes distributions

```bash
curl -fsSL https://github.com/Oumbra/llm-launcher-releases/releases/latest/download/install.sh | sh
```

Le script télécharge la dernière version, vérifie son empreinte SHA-256, puis installe le programme dans `~/.local/bin/llm-launcher` et l'ajoute au menu des applications. Il ne demande pas les droits d'administrateur. Le relancer met à jour.

À la main, le résultat est le même :

```bash
chmod +x LLM-Launcher_<version>_linux-x86_64
./LLM-Launcher_<version>_linux-x86_64 --install
```

Sans `--install`, le programme s'ouvre directement, sans rien installer. Pour le retirer, en gardant les réglages et les modèles : `~/.local/bin/llm-launcher --uninstall`.

Un seul programme sert pour toutes les distributions à glibc 2.28 ou plus récente (2018), et pour tous les bureaux : GNOME, KDE Plasma, Sway et les autres sous Wayland, ainsi que X11. Il choisit Wayland quand la session le propose, sinon X11.

### Paquets par distribution

Une installation de bureau a déjà ces bibliothèques. Si la fenêtre ne s'ouvre pas (système minimal, gestionnaire de fenêtres seul), les ajouter :

| Distribution | Commande |
| --- | --- |
| Debian, Ubuntu, Mint, Pop!_OS | `sudo apt install curl libxkbcommon-x11-0 libx11-xcb1 libxcursor1 libxi6 libwayland-client0 libwayland-egl1 libegl1 libgl1-mesa-dri mesa-vulkan-drivers libvulkan1 xdg-desktop-portal xdg-utils` |
| Fedora, RHEL, Rocky, AlmaLinux | `sudo dnf install libxkbcommon-x11 libX11-xcb libXcursor libXi libwayland-client libwayland-egl mesa-libEGL mesa-dri-drivers mesa-vulkan-drivers vulkan-loader xdg-desktop-portal xdg-utils` |
| Arch, Manjaro, EndeavourOS, CachyOS | `sudo pacman -S --needed libxkbcommon-x11 libx11 libxcursor libxi wayland mesa vulkan-icd-loader xdg-desktop-portal xdg-utils` |
| openSUSE | `sudo zypper install libxkbcommon-x11-0 libX11-xcb1 libXcursor1 libXi6 libwayland-client0 libwayland-egl1 Mesa-libEGL1 Mesa-dri libvulkan1 xdg-desktop-portal xdg-utils` |

Les fenêtres de choix de fichier passent par `xdg-desktop-portal` : il faut aussi la variante du bureau (`xdg-desktop-portal-gnome`, `-kde`, `-wlr`, `-hyprland`…), installée d'office avec GNOME et KDE.

Cas particuliers :

- **NixOS** : activer `programs.nix-ld`, ou lancer le programme avec `steam-run`.
- **Bazzite, Silverblue et autres systèmes immuables** : l'installation va dans le dossier personnel, rien n'est à ajouter au système.
- **Alpine et autres systèmes musl**, **processeurs ARM** : non pris en charge.

### Moteurs sous Linux

NInfer, Strata et Basalt s'installent depuis l'application. Pour llama.cpp, avec un pilote NVIDIA 580 ou plus récent :

```bash
d=~/.local/share/llm-launcher/llama
mkdir -p "$d"
curl -fsSL 'https://api.github.com/repos/ggml-org/llama.cpp/releases?per_page=1' |
  grep -oE 'https://[^" )]*bin-ubuntu-cuda-13[^" )]*-x64\.tar\.gz' | sort -u |
  while read -r url; do curl -fL "$url" | tar xz -C "$d" --strip-components=1; done
```

C'est l'emplacement que le lanceur utilise par défaut ; il met ensuite llama.cpp à jour lui-même.

Les programmes publiés de llama.cpp (CUDA) et de Basalt demandent la glibc 2.38 : Ubuntu 24.04, Debian 13, Fedora 39, openSUSE Tumbleweed, Arch, ou plus récent. Sur une distribution plus ancienne, le lanceur fonctionne, mais llama.cpp est à compiler soi-même ; indiquer ensuite son `llama-server` dans Paramètres.

## Mettre à jour

Paramètres › Application : version installée, dernière version publiée, bouton Vérifier.
La case « Mise à jour automatique » (décochée par défaut) télécharge chaque nouvelle version et
l'installe à la fermeture du lanceur. Chaque programme est vérifié par son empreinte SHA-256 avant
d'être installé.

## Vérifier un programme à la main

Chaque programme est publié avec son empreinte, dans un fichier du même nom terminé par `.sha256`.

```powershell
(Get-FileHash .\LLM-Launcher_<version>.exe -Algorithm SHA256).Hash    # Windows
```

```bash
sha256sum -c LLM-Launcher_<version>_linux-x86_64.sha256               # Linux
```
