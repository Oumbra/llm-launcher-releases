# LLM Launcher

Versions publiées de LLM Launcher, lanceur Windows pour faire tourner un modèle de langage en local
(llama.cpp, NInfer et autres moteurs) et y brancher un harnais de code.

## Installer

1. Ouvrir la [dernière version](https://github.com/Oumbra/llm-launcher-releases/releases/latest).
2. Télécharger `LLM-Launcher_<version>.exe` et le ranger dans un dossier à soi.
3. Le lancer. L'exe n'est pas signé : Windows SmartScreen peut afficher « Windows a protégé votre
   ordinateur » ; choisir « Informations complémentaires » puis « Exécuter quand même ».

Configuration visée : Windows 10 ou 11 x64, carte graphique NVIDIA.

## Mettre à jour

Paramètres › Application : version installée, dernière version publiée, bouton Vérifier.
La case « Mise à jour automatique » (décochée par défaut) télécharge chaque nouvelle version et
l'installe à la fermeture du lanceur. Chaque exe est vérifié par son empreinte SHA-256 avant
d'être installé.

## Vérifier un exe à la main

Chaque version publie aussi `LLM-Launcher_<version>.exe.sha256` :

```powershell
(Get-FileHash .\LLM-Launcher_<version>.exe -Algorithm SHA256).Hash
```

Le résultat doit être celui du fichier `.sha256`.
