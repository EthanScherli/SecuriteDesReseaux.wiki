# TP6 - Exploitation & post-exploitation : entrer, pivoter, monter root

## Mission 0 & 1 - Reconnaissance et exécution de code à distance sur ActiveMQ

<img width="1400" height="600" alt="Capture d&#39;écran 2026-12-13 102020" src="https://github.com/user-attachments/assets/db848c04-d472-4edf-83c6-0ace56d894f6" />

---

## Mission 2 - Pivot réseau vers la zone interne

Depuis le conteneur d'attaque (`172.23.0.2`), le sous-réseau interne `172.24.0.0/24` est injoignable directement (`ping` en échec à 100 % de perte).
* `172.24.0.3:22` (SSH)
* `172.24.0.4:80` (Portail web interne)
* `172.24.0.5:3306` (Base de données MySQL)
* `172.24.0.6:8080` (Service applicatif interne)

<img width="1562" height="283" alt="Capture d&#39;écran 2026-12-13 101541" src="https://github.com/user-attachments/assets/d098e97b-94cc-428d-8c5d-72981fbbfb95" />

<img width="1397" height="765" alt="Capture d&#39;écran 2026-12-13 102159" src="https://github.com/user-attachments/assets/4a612451-bb6a-4eef-b58d-df5195164eac" />

---

## Mission 3 - Mouvement latéral SSH et énumération SUID

À l'aide des identifiants `jump` / `jump3r!` via le module `auxiliary/scanner/ssh/ssh_login`, un accès shell est obtenu sur le serveur interne `internal` (`172.24.0.3`). L'énumération des binaires possédant le bit SUID (`find / -perm -4000 2>/dev/null`) met en évidence une anomalie : `/usr/bin/find` s'exécute avec les privilèges de son propriétaire (`root`).

<img width="715" height="356" alt="Capture d&#39;écran 2026-12-13 102546" src="https://github.com/user-attachments/assets/6bd32859-76a1-414d-b59e-e010c130d01a" />

---

## Mission 4 - Élévation de privilèges `root` et extraction MySQL

L'option `-exec` du binaire SUID `/usr/bin/find` permet d'exécuter un sous-shell conservant l'identifiant effectif `root` (`find . -exec /bin/sh -p \; -quit` → `euid=0(root)`), autorisant la lecture de `/etc/shadow`. En parallèle, l'interrogation de la base MySQL interne (`172.24.0.5`) via `auxiliary/admin/mysql/mysql_sql` permet d'extraire le secret de la table `corpdb.secrets` (`FLAG{deep_dive_db_access}`).

<img width="907" height="167" alt="Capture d&#39;écran 2026-12-13 102625" src="https://github.com/user-attachments/assets/272ed4ed-8390-4c41-8ec0-148a07378e7d" />
<img width="637" height="318" alt="Capture d&#39;écran 2026-12-13 102850" src="https://github.com/user-attachments/assets/56b66fad-3a2e-4bd1-8c24-ed5348b5bddc" />

---

## Mission 5 - Extraction du flag du service HTTP interne

Depuis le shell `root` obtenu sur `172.24.0.3`, une requête HTTP brute forgée via les descripteurs de fichiers Bash (`/dev/tcp/172.24.0.6/8080`) permet d'interroger le service interne isolé et de récupérer le second flag (`FLAG{lateral_movement_success}`).

<img width="797" height="42" alt="Capture d&#39;écran 2026-12-13 102735" src="https://github.com/user-attachments/assets/d0505531-2a74-4a5d-8046-a8fa9f50a4d2" />

---

| Étape d'attaque | Cause | Parade principale | Risque résiduel |
|---|---|---|---|
| **1. RCE ActiveMQ** (`CVE-2023-46604`) | Broker obsolète (5.17.3) et port OpenWire (61616) exposé. | **Patch management** (mise à jour vers ≥ 5.18.3), **attack surface reduction** (ne pas exposer 61616 sur Internet), WAF. | Vulnérabilité **zero-day** non encore publiée ou délai avant l'application du correctif. |
| **2. Pivot réseau** (`autoroute`) | Serveur DMZ *dual-homed* sans filtrage entre DMZ et LAN interne. | **Network segmentation**, pare-feu interne (*deny by default*), architecture **Zero Trust** et bastion dédié. | Compromission légitime du bastion ou mauvaise règle de filtrage autorisant un flux latéral. |
| **3. Accès SSH interne** (`jump`) | Mot de passe faible et authentification par mot de passe autorisée. | **Multi-Factor Authentication (MFA)**, authentification par clés SSH uniquement, restriction par IP source, **Fail2ban**. | Vol d'une clé privée SSH non chiffrée sur le poste d'un administrateur. |
| **4. Escalade `root`** (SUID `find`) | Bit SUID attribué par erreur à un binaire capable d'exécuter des commandes. | **Principle of Least Privilege**, audit régulier des binaires SUID/SGID, flag noyau `no_new_privs`. | Autre vecteur d'élévation locale (mauvaise configuration `sudo`, tâche `cron` modifiable, faille noyau). |