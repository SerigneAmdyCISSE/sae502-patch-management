# SAÉ 5.02 — Gestion automatisée des correctifs de sécurité Ubuntu

**Étudiant :** Serigne Amdy CISSE  
**Formation :** BUT Réseaux et Télécommunications  
**Projet :** Automatisation et contrôle des correctifs de sécurité sur Ubuntu avec Ansible et Docker Compose  
**Date de soutenance prévue :** 8&14 décembre 2026

## 1. Contexte et objectifs

Ce projet consiste à concevoir une solution permettant de contrôler et de préparer la gestion des correctifs de sécurité sur des serveurs Ubuntu 24.04 LTS à l'aide d'Ansible.

L'objectif est de disposer d'un processus reproductible et maîtrisé qui permet de :

- Vérifier l'état et la disponibilité des machines cibles avant toute opération.
- Contrôler l'intégrité du gestionnaire de paquets APT/DPKG.
- Vérifier l'espace disque disponible et l'absence de verrous APT/DPKG.
- Configurer une politique limitant les mises à jour aux origines autorisées.
- Simuler les mises à jour de sécurité sans installer les paquets.
- Identifier les paquets proposés et les éventuels avertissements.
- Générer des rapports locaux afin de conserver une trace des opérations.
- Prévoir une application des correctifs soumise à des conditions de validation.
- Éviter tout redémarrage automatique des machines.

Ansible est exécuté dans un conteneur Docker, orchestré avec Docker Compose, afin de séparer l'environnement d'automatisation du système hôte.

**Important :** dans l'état actuel du projet, les contrôles et la simulation sont réalisés. L'application réelle des correctifs est réservée à la démonstration finale.

## 2. Environnement de laboratoire

Le laboratoire repose sur deux machines virtuelles Ubuntu Server 24.04 LTS hébergées sous VMware Workstation/Player.

| Rôle | Nom d'hôte | Adresse IP privée | Système |
|---|---|---|---|
| Contrôleur Ansible | vm1-control | 192.168.75.10 | Ubuntu Server 24.04 LTS |
| Serveur cible | vm2-target | 192.168.75.11 | Ubuntu Server 24.04 LTS |

Chaque machine dispose d'une interface NAT pour l'accès réseau et d'une interface Host-only pour les communications privées du laboratoire.

L'utilisateur d'administration distant est `adminlab`. L'authentification SSH repose sur une clé Ed25519.

### 2.1. Architecture générale

- `vm1-control` héberge le dépôt Git, Docker et Docker Compose.
- Le conteneur `sae502-ansible` exécute Ansible.
- Le conteneur accède au dépôt via un montage de volume.
- La clé SSH privée et le fichier `known_hosts` sont montés en lecture seule.
- `vm2-target` reçoit les opérations d'administration à distance.

## 3. Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Ubuntu Server 24.04 LTS | Système des machines virtuelles |
| Ansible | Automatisation de l'administration |
| Docker | Conteneurisation de l'environnement Ansible |
| Docker Compose | Orchestration du conteneur |
| OpenSSH | Connexion sécurisée entre les machines |
| APT / DPKG | Gestion des paquets |
| Git et GitHub | Gestion et suivi du code source |
| VMware | Hébergement du laboratoire virtuel |

## 4. Structure du dépôt

```text
sae502/
├── ansible.cfg
├── compose.yaml
├── Dockerfile
├── README.md
│
├── inventory/
│   ├── hosts.yml
│   └── group_vars/
│       └── targets.yml
│
├── playbooks/
│   ├── test_connection.yml
│   ├── test_prechecks.yml
│   ├── test_simulation.yml
│   ├── test_update_cache.yml
│   ├── test_unreachable_report.yml
│   └── simulation.yml
│
├── roles/
│   └── patch_management/
│       ├── defaults/
│       │   └── main.yml
│       ├── tasks/
│       │   ├── main.yml
│       │   ├── prechecks.yml
│       │   ├── configure_blacklist.yml
│       │   ├── update_cache.yml
│       │   ├── simulate_patches.yml
│       │   ├── apply_patches.yml
│       │   └── generate_report.yml
│       └── templates/
│           └── 50unattended-upgrades.j2
│
├── docs/
│   ├── politique-securite.md
│   └── tests/
│       ├── test-connexion-ansible.txt
│       └── test-indisponibilite.txt
│
└── reports/
    ├── rapport-simulation-vm2-target.md
    └── test-unreachable.md
```

## 5. Fonctionnement de la solution

Le processus de gestion des correctifs est organisé en plusieurs étapes.

### 5.1. Précontrôles

Avant toute opération, Ansible vérifie notamment :

- Les privilèges nécessaires.
- L'intégrité de la base de paquets avec `dpkg --audit`.
- La cohérence des dépendances avec `apt-get check`.
- L'espace disque disponible sur la partition racine.
- L'absence de verrous APT et DPKG.

Ces vérifications permettent d'éviter de lancer une opération dans un environnement présentant un problème connu.

### 5.2. Configuration de la politique de sécurité

Ansible déploie une configuration `unattended-upgrades` qui limite les origines autorisées.

La politique distingue les dépôts de sécurité des autres dépôts Ubuntu et permet de définir une liste de paquets exclus.

La configuration désactive l'installation automatique des mises à jour par `unattended-upgrades` et interdit les redémarrages automatiques.

### 5.3. Actualisation des index APT

La commande `apt-get update` actualise les informations des dépôts.

Cette opération ne constitue pas une installation de correctifs.

### 5.4. Simulation des correctifs

La commande `unattended-upgrade --dry-run --debug` permet d'étudier les mises à jour proposées sans installer les paquets.

Ansible récupère les résultats, extrait les paquets proposés, applique les exclusions configurées et détecte les avertissements de dépendances.

La simulation produit un statut :

- `SUCCES` : simulation sans avertissement détecté.
- `AVERTISSEMENT` : simulation terminée, mais un avertissement a été détecté.
- `ECHEC` : la commande de simulation a échoué.

Un résultat avec avertissement ne doit pas être considéré comme une validation de l'application des correctifs.

### 5.5. Génération des rapports

Les rapports sont générés sur la machine contrôleur, dans le dossier `reports/`.

Ils permettent de conserver une trace des simulations, des paquets proposés, des exclusions et des avertissements détectés.

### 5.6. Application des correctifs

Le rôle contient une tâche préparant l'application réelle des correctifs. Elle comporte une vérification du statut de simulation avant l'application.

L'application réelle n'a pas encore été exécutée dans le cadre de la préparation du projet. Elle sera présentée et testée lors de la démonstration, après validation des conditions nécessaires.

Aucun redémarrage automatique n'est effectué.

## 6. Installation et utilisation

### 6.1. Prérequis

Sur la machine contrôleur :

- Ubuntu Server 24.04 LTS.
- Docker.
- Docker Compose.
- Git.
- Une clé SSH Ed25519 permettant l'accès à la machine cible.
- Une connectivité SSH entre le contrôleur et la cible.

### 6.2. Récupération du dépôt

```bash
git clone https://github.com/SerigneAmdyCISSE/sae502-patch-management.git
cd sae502-patch-management
```

### 6.3. Construction de l'image Ansible

```bash
docker compose build
```

### 6.4. Vérification de l'environnement Ansible

```bash
docker compose run --rm ansible ansible --version
```

### 6.5. Vérification de la connexion SSH

```bash
docker compose run --rm ansible ansible-playbook \
  -i inventory/hosts.yml \
  playbooks/test_connection.yml
```

### 6.6. Exécution des précontrôles

```bash
docker compose run --rm ansible ansible-playbook \
  -i inventory/hosts.yml \
  playbooks/test_prechecks.yml -K
```

### 6.7. Exécution de la simulation

```bash
docker compose run --rm ansible ansible-playbook \
  -i inventory/hosts.yml \
  playbooks/test_simulation.yml -K
```

Le mot de passe demandé par `-K` correspond au mot de passe sudo de l'utilisateur distant.

### 6.8. Consultation des rapports

```bash
ls -lh reports/
cat reports/rapport-simulation-vm2-target.md
```

## 7. Résultats des tests et état actuel

Les tests réalisés permettent de vérifier plusieurs éléments du projet :

- La connexion SSH entre le contrôleur et la cible.
- L'exécution d'Ansible dans le conteneur Docker.
- Les précontrôles du serveur cible.
- L'actualisation des index APT.
- La simulation des mises à jour.
- La génération d'un rapport en cas d'indisponibilité de la cible.

### Résultat de la dernière simulation

La dernière simulation sur `vm2-target` a détecté 81 paquets proposés et un avertissement relatif à une dépendance du noyau : `linux-tools-common`.

La version candidate concernée provient du dépôt `noble-updates`, qui n'est pas autorisé par la politique de sécurité retenue.

Le statut obtenu est donc `AVERTISSEMENT`.

Ce résultat est conservé dans `reports/rapport-simulation-vm2-target.md`. Il démontre que la solution détecte et signale une situation nécessitant une analyse avant toute application.

**Aucune mise à jour réelle n'a été installée lors de cette simulation.**

## 8. Politique de sécurité

Les principes retenus pour le projet sont les suivants :

- Limiter les origines de paquets autorisées.
- Exécuter les précontrôles avant les opérations APT.
- Simuler les mises à jour avant toute application.
- Bloquer l'application si la simulation n'est pas valide.
- Conserver les rapports sur le contrôleur.
- Ne jamais redémarrer automatiquement une machine.
- Ne pas installer de correctifs sans validation explicite.

Les détails de cette politique sont disponibles dans `docs/politique-securite.md`.

## 9. Gestion du code source

Le projet est versionné sur GitHub :

https://github.com/SerigneAmdyCISSE/sae502-patch-management

Le dépôt permet de conserver l'historique des modifications, de suivre l'évolution des fichiers Ansible et de documenter les différentes étapes de réalisation.

## 10. Conclusion

Ce projet met en place une base d'automatisation permettant de contrôler la gestion des correctifs de sécurité sur Ubuntu Server 24.04 LTS.

L'utilisation d'Ansible, Docker Compose et GitHub permet de disposer d'un environnement reproductible, organisé et documenté.

La priorité est donnée à la maîtrise des opérations : les contrôles et les simulations précèdent toute application réelle, les avertissements sont conservés dans les rapports et aucun redémarrage automatique n'est autorisé.

L'application réelle des correctifs et sa validation feront partie de la démonstration finale.
