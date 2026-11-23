# Politique de sécurité et gestion des mises à jour automatiques

## 1. Politique de sécurité et sélection des correctifs

### 1.1. Dépôts pris en compte et fonctionnement de `Allowed-Origins`

La sélection repose sur l'outil natif `unattended-upgrades`, configuré via le fichier `/etc/apt/apt.conf.d/50unattended-upgrades`.

Le bloc `Unattended-Upgrade::Allowed-Origins` filtre les paquets candidats selon leur origine APT.

- **Origines autorisées :**
  - `Ubuntu:noble-security` : dépôt des correctifs de sécurité.
  - `Ubuntu:noble` : dépôt de base, conservé notamment pour permettre la résolution des dépendances nécessaires aux correctifs autorisés.

- **Origines non retenues pour la sélection générale :**
  - `noble-updates` : mises à jour ordinaires.
  - `noble-backports` : paquets issus des rétroportages.

**Remarque technique :** lors des simulations, certains paquets retenus présentaient une version identique publiée à la fois dans `noble-security` et `noble-updates`. Leur sélection est liée à la présence de cette version dans une origine autorisée. Cela ne signifie pas nécessairement que chaque paquet correspond individuellement à un avis CVE distinct.

### 1.2. Gestion des exclusions (`Package-Blacklist`)

Les paquets devant être explicitement exclus sont déclarés dans le bloc `Unattended-Upgrade::Package-Blacklist` du fichier `50unattended-upgrades`.

Ce mécanisme utilise des expressions régulières. Les exclusions configurées doivent être vérifiées lors de la simulation afin de confirmer qu'aucun paquet correspondant n'est retenu.

La liste des exclusions est définie selon les besoins du projet et pourra être adaptée avant toute application réelle.

### 1.3. Méthode Ansible et portée de la simulation

Le cycle prévu pour l'automatisation Ansible comprend quatre étapes :

1. **Identification** des mises à jour candidates et réalisation des pré-contrôles sur la cible.
2. **Simulation** de la sélection des correctifs, sans installation ni mise à niveau réelle des paquets.
3. **Génération d'un rapport** présentant les paquets retenus, les exclusions et les éventuels blocages.
4. **Application réelle**, uniquement après validation explicite de l'utilisateur.

Aucun redémarrage automatique ne doit être déclenché par le projet.

**Précision sur les effets locaux en mode simulation :**

- `apt-get update` actualise les index locaux APT. Cette opération n'installe, ne met à niveau et ne supprime aucun paquet.
- `unattended-upgrade --dry-run` simule la sélection et n'installe aucun paquet, mais peut télécharger les archives `.deb` dans le cache local. Cette commande est donc considérée comme une simulation sans modification des paquets installés, et non comme une opération sans aucun effet local.

---

## 2. Gestion des mises à jour automatiques Ubuntu

### 2.1. Configuration APT (`/etc/apt/apt.conf.d/20auto-upgrades`)

La configuration suivante a été appliquée et vérifiée sur la machine cible :

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "0";
```

- `Update-Package-Lists "1"` : conserve l'actualisation périodique des listes de paquets.
- `Unattended-Upgrade "0"` : désactive le déclenchement périodique des mises à niveau automatiques via cette configuration.

### 2.2. Timers systemd et prévention des conflits avec Ansible

Les timers natifs `apt-daily.timer` et `apt-daily-upgrade.timer` existent toujours sur la machine cible.

La configuration précédente ne signifie donc pas que tous les mécanismes automatiques Ubuntu sont désactivés au niveau systemd.

Avant toute intervention Ansible susceptible d'interagir avec APT ou dpkg, les précautions suivantes sont prévues :

- Vérifier l'état des services et opérations APT en cours.
- Contrôler la disponibilité des verrous APT/dpkg avant toute opération.
- Ne pas lancer l'application de correctifs si une autre opération APT/dpkg est en cours.
- Prévoir une attente contrôlée ou l'abandon de l'opération en cas de conflit.
- Effectuer une simulation et produire un rapport avant toute application réelle.

L'objectif est d'éviter les opérations concurrentes entre les mécanismes automatiques Ubuntu et les tâches Ansible.

### 2.3. Politique de redémarrage

Le projet n'autorise aucun redémarrage automatique après l'application de correctifs.

Tout redémarrage éventuellement nécessaire devra faire l'objet d'une décision explicite et d'une validation distincte.
