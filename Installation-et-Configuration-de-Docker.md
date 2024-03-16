# Installation et Configuration de Docker

## Introduction

Cette page guide à travers les étapes nécessaires pour installer et configurer Docker sur différents systèmes d'exploitation.

## Prérequis

- Accès à un terminal ou ligne de commande.
- Droits d'administrateur ou accès root sur le système.

## Installation sur Windows

1. Téléchargez Docker Desktop pour Windows depuis le site officiel de Docker.
2. Exécutez l'installateur et suivez les instructions.
3. Après l'installation, lancez Docker Desktop pour finaliser la configuration.

## Installation sur macOS

1. Téléchargez Docker Desktop pour macOS depuis le site officiel de Docker.
2. Ouvrez le fichier `.dmg` téléchargé et glissez Docker dans le dossier Applications.
3. Ouvrez Docker depuis le dossier Applications.

## Installation sur Linux

Les commandes varient selon la distribution Linux. Voici un exemple pour Ubuntu :

`sudo apt-get update`
`sudo apt-get install docker-ce docker-ce-cli containerd.io`

## Configuration Post-Installation

Utilisateurs Non-root : Pour exécuter Docker sans sudo, ajoutez votre utilisateur au groupe Docker :

`sudo usermod -aG docker votre_utilisateur`

Démarrage Automatique de Docker : Assurez-vous que Docker démarre avec votre système :


`sudo systemctl enable docker`

## Vérification de l'Installation

Vérifiez que Docker est correctement installé et fonctionne :


`docker --version`
`docker run hello-world`



Retour à la [page principale.](https://github.com/olexdziuba/docker/wiki/Guide-d'Utilisation-Docker)

