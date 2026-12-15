# SAÉ 5.02 — Gestion automatisée des correctifs de sécurité Ubuntu

**Étudiant :** Serigne Amdy CISSE  
**Formation :** BUT Réseaux et Télécommunications  
**Projet :** Automatisation et contrôle des correctifs de sécurité sur Ubuntu avec Ansible, Ansible Vault et Docker Compose  
**Date de soutenance :** 16 décembre 2026

## 1. Contexte et objectifs

Ce projet consiste à concevoir une solution permettant de contrôler et de préparer la gestion des correctifs de sécurité sur des serveurs Ubuntu 24.04 LTS à l'aide d'Ansible.

L'objectif est de disposer d'un processus reproductible et maîtrisé qui permet de :

- Vérifier l'état et la disponibilité des machines cibles avant toute opération.
- Contrôler l'intégrité du gestionnaire de paquets APT/DPKG.
- Vérifier l'espace disque disponible et l'absence de verrous APT/DPKG.
- Configurer une politique limitant les mises à jour aux origines autorisées (`noble-security`).
- Appliquer une liste noire native (`Package-Blacklist`) pour bloquer les paquets sensibles.
- Simuler les mises à jour de sécurité sans installer les paquets (`--dry-run`).
- Identifier les paquets proposés et les éventuels avertissements.
- Générer des rapports locaux afin de conserver une trace des opérations.
- Protéger les identifiants sensibles (`sudo`) avec **Ansible Vault**.
- Prévoir une application des correctifs soumise à des conditions strictes de validation.
- Éviter tout redémarrage automatique des machines.

Ansible est exécuté dans un conteneur Docker éphémère (`--rm`), orchestré avec Docker Compose, afin de séparer l'environnement d'automatisation du système hôte.

**Important :** dans l'état actuel du projet, les contrôles et la simulation sont réalisés. L'application réelle des correctifs est préparée dans le rôle et réservée à une validation contrôlée.

## 2. Environnement de laboratoire

Le laboratoire repose sur deux machines virtuelles Ubuntu Server 24.04 LTS hébergées sous VMware Workstation/Player.

| Rôle | Nom d'hôte | Adresse IP privée | Système |
|---|---|---|---|
| Contrôleur Ansible | `vm1-control` | `192.168.75.10` | Ubuntu Server 24.04 LTS |
| Serveur cible | `vm2-target` | `192.168.75.11` | Ubuntu Server 24.04 LTS |

Chaque machine dispose d'une interface NAT pour l'accès réseau et d'une interface Host-only pour les communications privées du laboratoire.

L'utilisateur d'administration distant est `adminlab`. L'authentification SSH repose sur une clé Ed25519 et le mot de passe d'élévation de privilèges (`sudo`) est chiffré avec Ansible Vault.

### 2.1. Architecture générale

- `vm1-control` héberge le dépôt Git, Docker et Docker Compose.
- Le conteneur éphémère `sae502-ansible` exécute Ansible.
- Le conteneur accède au dépôt via un montage de volume.
- La clé SSH privée et le fichier `known_hosts` sont montés en lecture seule.
- `vm2-target` reçoit les opérations d'administration à distance.

## 3. Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Ubuntu Server 24.04 LTS | Système des machines virtuelles |
| Ansible | Automatisation de l'administration |
| Ansible Vault | Chiffrement AES-256 des secrets (`vault_become_password`) |
| Docker | Conteneurisation de l'environnement Ansible |
| Docker Compose | Orchestration du conteneur |
| OpenSSH | Connexion sécurisée entre les machines |
| APT / DPKG | Gestion des paquets et filtrage natif |
| Git et GitHub | Gestion et suivi du code source |
| VMware | Hébergement du laboratoire virtuel |

## 4. Structure du dépôt

```text
sae502/
├── docs/          # Politique de sécurité et traces des tests initiaux
├── inventory/     # Inventaire des cibles et variables chiffrées (Ansible Vault)
├── playbooks/     # Playbooks principaux (connexion, simulation, cible injoignable)
├── reports/       # Rapports Markdown générés automatiquement après exécution
└── roles/         # Rôle Ansible patch_management (précontrôles, APT, simulation, rapport)
```

## 5. Fonctionnement de la solution

Le processus de gestion des correctifs est organisé en plusieurs étapes au sein du rôle `patch_management`.

### 5.1. Précontrôles (`prechecks.yml`)

Avant toute opération, Ansible vérifie notamment :

- Les privilèges nécessaires (`become`).
- L'intégrité de la base de paquets avec `dpkg --audit`.
- La cohérence des dépendances avec `apt-get check`.
- L'espace disque disponible sur la partition racine.
- L'absence de verrous APT et DPKG.

Ces vérifications permettent d'éviter de lancer une opération dans un environnement présentant un problème connu.

### 5.2. Configuration de la politique de sécurité (`configure_blacklist.yml`)

Ansible déploie une configuration `unattended-upgrades` (via le template Jinja2 `50unattended-upgrades.j2`) qui limite les origines autorisées aux correctifs de sécurité (`noble-security`).

La politique permet de définir une liste de paquets exclus nativement via `Unattended-Upgrade::Package-Blacklist` (variable `patch_blacklist` dans `defaults/main.yml`, par exemple `bind9-dnsutils`).

La configuration désactive l'installation automatique quotidienne des mises à jour par `unattended-upgrades` (`20auto-upgrades`) et interdit les redémarrages automatiques.

### 5.3. Actualisation des index APT (`update_cache.yml`)

La commande `apt-get update` actualise les informations des dépôts.

Cette opération ne constitue pas une installation de correctifs.

### 5.4. Simulation des correctifs (`simulate_patches.yml`)

La commande `unattended-upgrade --dry-run --debug` permet d'étudier les mises à jour proposées sans installer les paquets.

Ansible récupère les résultats, extrait les paquets proposés, applique les exclusions configurées et détecte les avertissements de dépendances.

La simulation produit un statut :

- `SUCCES` : simulation sans avertissement détecté.
- `AVERTISSEMENT` : simulation terminée, mais un avertissement a été détecté.
- `ECHEC` : la commande de simulation a échoué.

Un résultat avec avertissement ne doit pas être considéré comme une validation de l'application des correctifs.

### 5.5. Génération des rapports (`generate_report.yml`)

Les rapports sont générés sur la machine contrôleur, dans le dossier `reports/`.

Ils permettent de conserver une trace des simulations, des paquets proposés, des exclusions et des avertissements détectés.

### 5.6. Application des correctifs (`apply_patches.yml`)

Le rôle contient une tâche préparant l'application réelle des correctifs. Elle comporte une vérification stricte du statut de simulation (`simulation_status == 'SUCCES'`) avant toute installation, suivie d'un post-contrôle `dpkg --audit` et d'une vérification de `/var/run/reboot-required`.

L'application réelle n'a pas été exécutée dans le cadre de la préparation du projet afin de préserver la reproductibilité des tests.

Aucun redémarrage automatique n'est effectué.

## 6. Installation et utilisation (Guide complet pas à pas)

Suivez ces étapes sur le contrôleur (`vm1-control`) pour reproduire et exécuter l'intégralité du projet de zéro.

### 6.1. Prérequis et installation sur le contrôleur

Sur `vm1-control` (Ubuntu Server 24.04 LTS), installer Git, Docker et Docker Compose :

```bash
sudo apt update && sudo apt install -y git docker.io docker-compose-v2
sudo usermod -aG docker $USER
```
*(Se déconnecter et se reconnecter pour appliquer l'ajout au groupe `docker`).*

### 6.2. Récupération du dépôt GitHub

```bash
git clone [https://github.com/SerigneAmdyCISSE/sae502-patch-management.git](https://github.com/SerigneAmdyCISSE/sae502-patch-management.git)
cd sae502-patch-management
```

### 6.3. Configuration de l'accès SSH sans mot de passe vers la cible

Générer une paire de clés Ed25519 et la déployer sur `vm2-target` (`192.168.75.11`) :

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
ssh-copy-id adminlab@192.168.75.11
```

Tester la connexion SSH directe :

```bash
ssh adminlab@192.168.75.11 "hostname"
```

### 6.4. Construction de l'image Docker Ansible

Construire l'image du conteneur à partir du `Dockerfile` et du `compose.yaml` :

```bash
docker compose build
```

Vérifier l'environnement Ansible dans le conteneur éphémère :

```bash
docker compose run --rm ansible ansible --version
```

### 6.5. Configuration d'Ansible Vault (protection du mot de passe `sudo`)

Le mot de passe `sudo` de la cible est stocké de manière chiffrée (AES-256) dans `inventory/group_vars/all/vault.yml` (variable `vault_become_password`), puis référencé dans `inventory/group_vars/all/vars.yml`.

- **Pour créer et chiffrer un nouveau fichier de secrets :**

```bash
mkdir -p inventory/group_vars/all
cat << 'EOF' > inventory/group_vars/all/vault.yml
---
vault_become_password: "VOTRE_MOT_DE_PASSE_SUDO"
EOF
docker compose run --rm ansible ansible-vault encrypt inventory/group_vars/all/vault.yml
```

- **Pour modifier le secret chiffré existant :**

```bash
docker compose run --rm ansible ansible-vault edit inventory/group_vars/all/vault.yml
```

### 6.6. Vérification de la connexion SSH et du déchiffrement Vault

```bash
docker compose run --rm ansible ansible-playbook \
  -i inventory/hosts.yml \
  playbooks/test_connection.yml \
  --ask-vault-pass
```

### 6.7. Exécution de la simulation principale (précontrôles, politique APT et audit)

```bash
docker compose run --rm ansible ansible-playbook \
  -i inventory/hosts.yml \
  playbooks/simulation.yml \
  --ask-vault-pass
```

Le mot de passe demandé par `--ask-vault-pass` correspond au mot de passe maître défini lors du chiffrement Ansible Vault.

### 6.8. Consultation des rapports générés

```bash
ls -lh reports/
cat reports/rapport-simulation-vm2-target.md
```

### 6.9. Test de gestion d'incident (cible injoignable)

```bash
docker compose run --rm ansible ansible-playbook \
  -i inventory/hosts.yml \
  playbooks/test_unreachable_report.yml
cat reports/test-unreachable.md
```

## 7. Résultats des tests et état actuel

Les tests réalisés permettent de vérifier l'ensemble de la chaîne :

- La connexion SSH entre le contrôleur et la cible (`ok=1, failed=0`).
- L'exécution d'Ansible dans le conteneur Docker éphémère (`--rm`).
- Le déchiffrement des secrets avec Ansible Vault (`--ask-vault-pass`).
- L'idempotence des tâches de configuration APT lors des relances successives.
- Les précontrôles du serveur cible (droits root, DPKG, espace disque, verrous APT).
- L'actualisation des index APT et la simulation des mises à jour.
- La génération d'un rapport en cas d'indisponibilité de la cible (`reports/test-unreachable.md`).

### Résultat de la dernière simulation

La dernière simulation sur `vm2-target` a détecté **100 paquets proposés et retenus**, après blocage natif par `Package-Blacklist` du paquet exclu (`bind9-dnsutils`) et de ses dépendances directes (`bind9-libs`, `bind9-host`), ainsi que 5 avertissements de dépendances liés aux vérifications de cohérence APT (`sanity check failed`).

Le statut obtenu est donc `AVERTISSEMENT`.

Ce résultat est conservé dans `reports/rapport-simulation-vm2-target.md`. Il démontre que la solution détecte et signale toute dépendance bloquée par la politique de sécurité avant toute application réelle.

**Aucune mise à jour réelle n'a été installée lors de cette simulation.**

## 8. Politique de sécurité

Les principes retenus pour le projet sont les suivants :

- Limiter les origines de paquets autorisées (`noble-security`).
- Exclure nativement les paquets critiques via `Package-Blacklist`.
- Exécuter les précontrôles avant les opérations APT.
- Simuler les mises à jour avant toute application.
- Bloquer l'application si la simulation n'est pas valide.
- Chiffrer les mots de passe avec Ansible Vault.
- Conserver les rapports sur le contrôleur.
- Ne jamais redémarrer automatiquement une machine.
- Ne pas installer de correctifs sans validation explicite.

Les détails de cette politique sont disponibles dans `docs/politique-securite.md`.

## 9. Gestion du code source

Le projet est versionné sur GitHub :

https://github.com/SerigneAmdyCISSE/sae502-patch-management

Le dépôt permet de conserver l'historique des modifications, de suivre l'évolution des fichiers Ansible et de documenter les différentes étapes de réalisation.

## 10. Conclusion

Ce projet met en place une base d'automatisation complète permettant de contrôler la gestion des correctifs de sécurité sur Ubuntu Server 24.04 LTS.

L'utilisation d'Ansible, Ansible Vault, Docker Compose et GitHub permet de disposer d'un environnement reproductible, sécurisé, organisé et documenté.

La priorité est donnée à la maîtrise des opérations : les contrôles et les simulations précèdent toute application réelle, les avertissements sont conservés dans les rapports et aucun redémarrage automatique n'est autorisé.
