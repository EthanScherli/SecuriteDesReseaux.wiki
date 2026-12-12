## Ethan Scherlippens | Sécurité des réseaux TP2
<img width="956" height="117" alt="image" src="https://github.com/user-attachments/assets/99433fa0-2a23-46b3-ada1-df199e66ef73" />

### 1. Mission 1a — Découverte des hôtes actifs (`nmap -sn`)
Balayage ping (`-sn`) sur les réseaux DMZ (`172.21.0.0/24`) et LAN (`172.22.0.0/24`) permettant d'identifier les cibles actives (`.10` à `.14`), en écartant les passerelles Kali (`.1`).

<img width="1712" height="530" alt="image" src="https://github.com/user-attachments/assets/c807e8b0-63a2-4347-ab86-d144a6980e37" />


### 2. Mission 1b — Cartographie des ports et versions des services (`nmap -sV`)
Détection des ports ouverts et des versions exactes des services exposés : Apache 2.4.69 (`172.21.0.10:80`), OpenSSH 8.9p1 (`172.21.0.11:22`), Redis 7.4.11 (`172.21.0.13:6379`), MySQL 8.0.43 (`172.22.0.12:3306`) et Samba smbd 4 (`172.22.0.13:139,445`).


<img width="853" height="817" alt="image" src="https://github.com/user-attachments/assets/39002004-a8af-4129-93bc-a672cb6f59fb" />

### 3. Mission 1d — Énumération avancée via scripts NSE (`nmap -sC` et `redis-info`)
Exécution des scripts par défaut (`-sC`) et du script `redis-info` révélant la méthode HTTP `TRACE` sur le serveur web, les empreintes de clés SSH et les informations système détaillées de l'instance Redis accessible sans authentification.


<img width="811" height="817" alt="image" src="https://github.com/user-attachments/assets/f2cd2edb-8100-4fe7-8a31-11ad92484c90" />

### 4. Mission 2a — Énumération des partages SMB (`smbclient`)
Inspection des partages sur `172.22.0.13` : accès anonyme autorisé sur `public` (révélant le compte de sauvegarde `adminservice` dans `policy.txt`), accès refusé en invité sur `staff`, puis lecture de `staff_roster.txt` avec le compte `jdoe`.



<img width="602" height="727" alt="image" src="https://github.com/user-attachments/assets/68d969e0-cf38-4b02-b54c-33c84696f8c6" />

### 5. Mission 2b — Accès à la base MySQL et exposition d'un secret en clair
Connexion à la base `employees` (`172.22.0.12`) et lecture de la table `system_config`, exposant le mot de passe en clair du compte de sauvegarde `adminservice` (`BaK-2024-c0ld!`).



<img width="747" height="797" alt="image" src="https://github.com/user-attachments/assets/045d5ace-3cdd-46ec-bc55-be6d35bb462c" />

### 6. Mission 2c — Énumération SNMP sur le routeur interne (`snmpwalk`)
Interrogation SNMPv2c de l'hôte `172.22.0.14` à l'aide de la communauté par défaut `public`, révélant l'équipement (`Cisco IOS ENUM-2901`, `enum-edge-router-01`), le contact (`noc@enum.lab`) et sa localisation physique.



<img width="1687" height="263" alt="image" src="https://github.com/user-attachments/assets/b9e840f9-6c35-4219-be5b-3f6582c12f53" />



### 7. Mission 2d — Capture réseau du trafic SYN et SNMP (`tshark`)
Capture de paquets sur l'interface bridge Docker (`172.22.0.0/24`) enregistrant simultanément un scan furtif SYN sur le port SMB (`445/tcp`) et les requêtes SNMP en clair (`161/udp`).



<img width="1715" height="691" alt="image" src="https://github.com/user-attachments/assets/62045c24-9278-49b2-93f3-29d662b3eea6" />

### 8. Mission 3 — Exploitation Path Traversal sur Apache 2.4.49 (`CVE-2021-41773`)
Confirmation de la version vulnérable (`Server: Apache/2.4.49`), recherche de l'exploit associé via `searchsploit` et preuve d'exploitation par lecture du fichier `/etc/passwd` via l'encodage `%2e`.

<img width="852" height="615" alt="image" src="https://github.com/user-attachments/assets/2bd1bfb6-2dca-4e1e-b453-c78f7ea21d3f" />


<img width="1436" height="455" alt="image" src="https://github.com/user-attachments/assets/24facbce-8666-475c-824a-c22eb377d4ac" />
