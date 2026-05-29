# Proxmox Cluster Manager - Documentation Complète

## Table des matières
1. [Introduction](#introduction)
2. [Architecture](#architecture)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Fonctionnalités](#fonctionnalités)
6. [API Endpoints](#api-endpoints)
7. [Utilisation](#utilisation)
8. [Sécurité](#sécurité)
9. [Déploiement Production](#déploiement-production)
10. [Dépannage](#dépannage)
11. [FAQ](#faq)
12. [Contribution](#contribution)

---

## Introduction

**Proxmox Cluster Manager** est un tableau de bord web complet et moderne pour monitorer, gérer et optimiser les clusters Proxmox VE. Il fournit une vue consolidée de votre infrastructure avec des analyses avancées, recommandations automatisées et outils de diagnostic.

### Caractéristiques principales

- **Monitoring en temps réel** : CPU, RAM, disque, réseau, I/O, métriques PSI
- **80+ vérifications d'optimisation** automatisées (IOMMU, ZFS/ARC, NUMA, VirtIO, etc.)
- **21 règles de diagnostic** avec analyse syslog et santé SMART
- **Benchmarks** persistants avec historique SQLite
- **Guest Agent intégré** : installation SSH en 1 clic, métriques complètes des VMs
- **Ceph Wizard** : déploiement Ceph automatisé avec interface TUI et web
- **God Mode** : actions VM/CT, purge Ceph, pré-vérification réplication
- **Architecture animée** : topologie cluster en temps réel (Corosync, Kronosnet, NTP)
- **Recommandations intelligentes** : sécurité, sauvegarde, HA, firewall, config VM

### Versioning
- **Version actuelle** : v4.0 (Ceph Wizard, God Mode, redesigned README)
- **License** : MIT
- **Auteur** : Ayi NEDJIMI Consultants

---

## Architecture

### Stack technique

Frontend (HTML5/JS/CSS3), Backend (Flask+Python 3.10+), API Proxmox HTTPS, SSH via Paramiko, Cluster Proxmox VE.

### Composants clés

- **Frontend** : index.html avec 11 onglets, responsive design
- **Backend** : app.py (3700+ lignes), Flask + routes API REST
- **Storage** : SQLite local pour benchmarks.db
- **Auth** : Ticket Proxmox avec CSRF, SSH one-time sessions

---

## Installation

### Prérequis
- Python 3.10+
- Proxmox VE 7.x/8.x/9.x
- Accès réseau à API Proxmox (port 8006)
- Linux, macOS ou Windows

### Linux/macOS

```bash
git clone https://github.com/ayinedjimi/proxmox-cluster-manager.git
cd proxmox-cluster-manager
pip install -r requirements.txt
cp config.example.py config.py
nano config.py
python app.py
```

Accès : http://localhost:5000

### Windows

```batch
winget install Python.Python.3.12
git clone https://github.com/ayinedjimi/proxmox-cluster-manager.git
cd proxmox-cluster-manager
pip install -r requirements.txt
copy config.example.py config.py
notepad config.py
python app.py
```

### Windows (Virtual Environment)

```batch
git clone https://github.com/ayinedjimi/proxmox-cluster-manager.git
cd proxmox-cluster-manager
python -m venv venv
.\\venv\\Scripts\\activate
pip install -r requirements.txt
copy config.example.py config.py
python app.py
```

---

## Configuration

### config.py - Paramètres clés

```python
PROXMOX_CLUSTER = {
    "hosts": ["192.168.1.10", "192.168.1.11", "192.168.1.12"],
    "port": 8006,
    "username": "root@pam",
    "password": "your_password",
}

WEB_HOST = "0.0.0.0"     # Adresse écoute
WEB_PORT = 5000          # Port HTTP
WEB_DEBUG = False        # Debug (False en prod)

REFRESH_INTERVAL = 10    # Auto-refresh (secondes)
STATUS_CACHE_TTL = 5     # Cache backend
SYSLOG_LINES = 100       # Lignes syslog
TASK_LIMIT = 20          # Tâches affichées
```

### Variables d'environnement (Sécurité recommandée)

```bash
export PROXMOX_PASSWORD="your_password"
export PROXMOX_USERNAME="monitoring@pve"
python app.py
```

### Créer utilisateur dédié Proxmox

```bash
pveum user add monitoring@pve --password
pveum acl modify / --users monitoring@pve --roles PVEAuditor
```

PVEAuditor = droits minimaux, lecture seule, parfait pour monitoring.

---

## Fonctionnalités (14 modules)

### 1. Quick View
- Score santé global (0-100)
- Indicateurs LED colorés
- Analyse corrélation nœuds
- État quorum/HA

### 2. Monitoring
Métriques temps réel par nœud/VM/CT :
- CPU, RAM, Swap, Disk, Load, I/O Wait, PSI
- Seuils : Normal/Warning/Critical
- Uptime, kernel version, services

### 3. Performance
- Graphiques Sparkline 24h
- Moyennes horaires
- Ratios vCPU
- Historique RRD

### 4. Benchmarks
- CPU, Mémoire, Disque, Réseau
- Historique SQLite persistant
- Comparaison diachronique

### 5. Storage
- Thin provisioning detection
- Overcommit warnings
- Par storage type (dir/lvmthin/ceph/nfs)
- Alertes capacité

### 6. Architecture
- Topologie cluster animée
- Quorum Corosync/Kronosnet
- Heartbeat visuel
- Synchronisation NTP

### 7. Optimizations
80+ vérifications : IOMMU, ZFS/ARC, NUMA, VirtIO, Windows, Ceph, etc.
Recommandations automatiques appliquées.

### 8. Diagnostics
21 règles de détection : Syslog, SMART, Services, DNS, Firewall, etc.
Solutions intégrées pour chaque anomalie.

### 9. Recommendations
Cluster-level, Node-level, VM/CT-level.
Sécurité, Backups, HA, Firewall, Config VM.

### 10. Audit
Score santé pondéré production-grade.
Historique vérifications, traçabilité.

### 11. God Mode
Actions avancées : Shutdown/Reboot, Snapshot/Clone, Ceph purge, Ansible.

### 12. Ceph Wizard
Déploiement automatisé : MON bootstrap, OSD creation, pool management.

### 13. Guest Agent
Installation 1-clic, métriques OS complètes (hostname, networks, filesystems, PSI).

### 14. Journaux
Cluster log, Syslog, Tasks, Erreurs.

---

## API Endpoints

### GET Endpoints
- GET /api/status : État complet cluster
- GET /api/storage : Analyse stockage
- GET /api/performance : Métriques performance
- GET /api/optimizations : Vérifications
- GET /api/recommendations : Recommandations
- GET /api/diagnostics : Diagnostics
- GET /api/logs : Journaux
- GET /api/architecture : Topologie
- GET /api/benchmark/history : Historique benchmarks

### POST Endpoints
- POST /api/benchmark : Lancer benchmark
- POST /api/install-agent : Installer Guest Agent
- POST /api/vm/action : Actions VM
- POST /api/ceph/install : Déployer Ceph
- POST /api/replication-check : Pré-vérifier réplication

### Exemples curl

```bash
curl http://localhost:5000/api/status | jq
curl http://localhost:5000/api/status?nocache=1 | jq
curl http://localhost:5000/api/recommendations | jq '.[] | select(.severity=="critical")'
```

---

## Sécurité

### Authentification
- Utilisateur dédié avec role PVEAuditor (lecture seule)
- Token API possible (futur)
- Variables d'environnement pour mot de passe

### Mot de passe
JAMAIS en clair. Utiliser variables d'env :
```bash
export PROXMOX_PASSWORD="..."
python app.py
```

### Réseau
- Port 5000 sur réseau interne uniquement
- UFW/iptables pour restriction
- Reverse proxy nginx + SSL/TLS en production

### Base de données
- SQLite local, permissions 0600
- Pas d'exposition externe
- Paramètres bindés (pas d'injection SQL)

---

## Déploiement Production

### Gunicorn

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 --timeout 60 app:app
```

### Systemd Service

Créer /etc/systemd/system/proxmox-manager.service :

```ini
[Unit]
Description=Proxmox Cluster Manager
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/proxmox-cluster-manager
ExecStart=/opt/proxmox-cluster-manager/venv/bin/gunicorn -w 4 -b 0.0.0.0:5000 app:app
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable proxmox-manager
sudo systemctl start proxmox-manager
```

### Nginx Reverse Proxy + SSL/TLS

```nginx
upstream proxmox_manager {
    server 127.0.0.1:5000;
}

server {
    listen 443 ssl http2;
    server_name proxmox-manager.example.com;
    
    ssl_certificate /etc/letsencrypt/live/proxmox-manager.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/proxmox-manager.example.com/privkey.pem;
    
    location / {
        proxy_pass http://proxmox_manager;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## Dépannage

### L'application ne démarre pas

Vérifier config.py, tester connectivité Proxmox :
```bash
curl -k https://192.168.1.10:8006/api2/json/version
```

### Port 5000 déjà utilisé

```bash
sudo lsof -i :5000
sudo kill -9 PID
# Ou changer WEB_PORT dans config.py
```

### Interface blanche / erreur 500

```bash
python app.py  # Voir stderr
curl http://localhost:5000/api/status  # Test API
```

### Benchmarks ne se lancent pas

Vérifier SSH :
```bash
ssh root@192.168.1.10 'uptime'
```

### Base de données corrompue

```bash
rm benchmarks.db
python app.py  # Recrée
```

### Performance lente

Augmenter cache :
```python
STATUS_CACHE_TTL = 15
REFRESH_INTERVAL = 30
```

---

## FAQ

**Q: Production-ready ?**
R: Oui, avec user dédié, reverse proxy nginx+SSL, firewall restricif.

**Q: Comment updater ?**
```bash
cd /opt/proxmox-cluster-manager
git pull origin master
pip install -r requirements.txt
sudo systemctl restart proxmox-manager
```

**Q: Fonctionne avec 1 nœud ?**
R: Oui, adaptez hosts dans config.py.

**Q: Docker compatible ?**
R: Oui, dockerfile inclus.

**Q: 100% local ?**
R: Oui, aucun serveur externe. SQLite local + API Proxmox locale.

---

## Contribution

### Signaler un bug
Ouvrir issue : https://github.com/ayinedjimi/proxmox-cluster-manager/issues
Inclure : version, logs d'erreur, étapes reproduction.

### Proposer une feature
Ouvrir issue avec tag [Feature], décrire cas d'usage.

### Contribuer du code
```bash
git clone https://github.com/YOUR_USERNAME/proxmox-cluster-manager.git
git checkout -b feature/my-awesome-feature
# ... développer ...
git commit -m "Add: description"
git push origin feature/my-awesome-feature
# Pull Request sur GitHub
```

### Guidelines
- Python : PEP 8, 100 char max
- JS : minifier avant merge
- Tests : ajouter si possible
- Docs : mettre à jour README/wiki
- Commits : clairs, anglais ou français

---

## Ressources

### Docs officielles
- [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- [Proxmox API](https://pve.proxmox.com/pve-docs/api-viewer/)
- [Flask Documentation](https://flask.palletsprojects.com/)

### Guides Ayi NEDJIMI
- Proxmox VE 9 : Guide Complet
- Guide d'Optimisation Proxmox VE 9.0
- Memento Securite Proxmox VE 9

### Community
- [Proxmox Forum](https://forum.proxmox.com/)
- [GitHub Issues](https://github.com/ayinedjimi/proxmox-cluster-manager/issues)
- [GitHub Discussions](https://github.com/ayinedjimi/proxmox-cluster-manager/discussions)

---

## License

MIT License - Copyright (c) 2026 Ayi NEDJIMI Consultants

Permission: use, modify, distribute freely with attribution.

---

## Support

📧 Email: contact@ayinedjimi-consultants.fr
🌐 Web: https://ayinedjimi-consultants.fr
💬 GitHub: https://github.com/ayinedjimi/proxmox-cluster-manager