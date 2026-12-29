# SecureTech Inc. — Architecture Réseau Sécurisée & Supervision SIEM (PC 2)

> **Université Mundiapolis Casablanca** — Cycle Ingénieur en Informatique (2e année)  
> **Module :** Sécurité Réseau & Supervision — Encadré par Dr. Saad KHOUDALI  
> **Auteur :** Abdelmoghit El Azzouzi (`PC 2 — Bureau 2 : Recherche & Supervision`)

---

## Architecture globale

![Architecture réseau sécurisée SecureTech Inc.](docs/architecture-securetech.jpg)

Ce dépôt documente la conception, le déploiement et la validation par tests de sécurité de l'infrastructure **Bureau 2 (Recherche & Supervision — PC 2)** dans le cadre du projet distribué **SecureTech Inc. (v2)**. L'architecture applique le principe du **moindre privilège** (*default-deny*) avec segmentation par zones VMware, détection d'intrusion réseau (**Suricata IDS**) et supervision centralisée (**Wazuh SIEM**).

---

## Plan d'adressage & composants (PC 2 — Bureau 2)

| Équipement / VM | OS / Solution | Interfaces & IP | Rôle & Services exposés |
| :--- | :--- | :--- | :--- |
| **OPNsense-2** | OPNsense (FreeBSD) | `WAN (em0 / VMnet2)` : `203.0.113.12/24`<br>`LAN VLAN 20 (em1 / VMnet3)` : `10.20.20.254/24` | Pare-feu périmétrique, routage statique inter-bureaux via WAN simulé (`203.0.113.0/24`), **Suricata IDS** (règles *ET Open*), export Syslog (`514/udp`) |
| **Serveur SIEM** | Wazuh All-in-One | `VLAN 20` : `10.20.20.10/24` (`gw .254`) | Collecte & corrélation centralisée : Dashboard HTTPS (`:443`), Agents Wazuh (`:1514/:1515`), API (`:55000`), Syslog (`:514/udp`) |
| **Serveur Applicatif** | Debian 12 minimal | `VLAN 20` : `10.20.20.20/24` (`gw .254`) | Services applicatifs **Nginx** (`:80/:443`) + **MariaDB** (`:3306`) + **Agent Wazuh** actif remontant les journaux système/SSH/web |

---

## Mesures de sécurité déployées

- **Segmentation réseau stricte :** Isolation du **VLAN 20 (`10.20.20.0/24`)** derrière `OPNsense-2` avec politique *default-deny* sur le WAN et règles explicites uniquement pour les flux autorisés (syslog `514/udp`, agents Wazuh `1514-1515/tcp`, administration contrôlée).
- **Détection d'intrusion réseau (IDS) :** Activation de **Suricata** sur `OPNsense-2` avec jeux de règles *Emerging Threats Open (ET Open)* et transmission des alertes EVE/Syslog vers le serveur SIEM.
- **Supervision centralisée SIEM (Wazuh) :**
  - Enrôlement et supervision en temps réel de l'agent Wazuh installé sur le serveur applicatif Debian 12 (`10.20.20.20`).
  - Centralisation des journaux pare-feu OPNsense et alertes Suricata via `514/udp`.
  - Tableaux de bord d'événements de sécurité, authentification SSH, intégrité des fichiers (FIM) et conformité.

---

## Validation & Tests de sécurité réalisés

| Catégorie | Scénario testé | Résultat observé |
| :--- | :--- | :--- |
| **Connectivité & Routage** | Vérification interfaces `OPNsense-2` (`em0 → VMnet2`, `em1 → VMnet3`), passerelle `10.20.20.254` et routage vers le WAN simulé `203.0.113.0/24` | **Validé** — trafic interne VLAN 20 et WAN simulé opérationnels |
| **Filtrage Pare-feu** | Vérification des règles *moindre privilège* entre WAN (`203.0.113.0/24`) et VLAN 20 (`10.20.20.0/24`) | **Validé** — ports non autorisés bloqués et journalisés |
| **Services Applicatifs** | Accessibilité Nginx (`:80/:443`) & MariaDB (`:3306`) sur `10.20.20.20` depuis le réseau autorisé | **Validé** — services actifs et supervisés |
| **Supervision SIEM & Détection Brute-Force SSH** | Simulation de **6 tentatives d'authentification SSH échouées** ciblant le serveur applicatif Debian 12 (`10.20.20.20`) | **Détecté en temps réel** — incrémentation immédiate des alertes d'authentification dans Wazuh Dashboard (`12 → 18` alertes corrélées) |
| **IDS Suricata & Syslog** | Collecte des journaux pare-feu et alertes Suricata sur le serveur Wazuh (`10.20.20.10:514/udp`) | **Validé** — ingestion confirmée dans le SIEM |

---

## Stack technique

- **Pare-feu & IDS :** OPNsense, Suricata (ET Open)
- **SIEM & Détection :** Wazuh All-in-One (Manager, Indexer, Dashboard, Agents)
- **Systèmes & Services :** Debian 12, Nginx, MariaDB, OpenSSH, Syslog
- **Virtualisation :** VMware Workstation (LAN Segments & VMnet dédiés)

---

*Projet académique réalisé en environnement de laboratoire isolé (plage RFC 5737 `203.0.113.0/24` et sous-réseaux privés RFC 1918).*
