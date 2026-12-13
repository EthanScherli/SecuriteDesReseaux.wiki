### 1.1 Empoisonnement du cache ARP de la victime (Task 1)
Avant l'attaque, un simple `ping` permet à la machine victime `A` (`10.9.0.5`) d'apprendre la véritable adresse MAC de `B` (`10.9.0.6` -> `02:42:0a:09:00:06`). Depuis la machine attaquante `M` (`10.9.0.105`), j'ai forgé une requête ARP en usurpant l'adresse IP de `B` afin d'associer cette IP à ma propre adresse MAC (`02:42:0a:09:00:69`) dans la table ARP de `A`.

<img width="1720" height="575" alt="image" src="https://github.com/user-attachments/assets/0a3197fd-d1b4-4c6b-8649-2ac31b734867" />

### 1.2 Interception Man-in-the-Middle sur Telnet (Task 2)
En activant le routage IP (`ip_forward=1`) et en empoisonnant en parallèle les caches ARP de `A` et `B`, tout le trafic entre les deux machines passe par `M`. Comme Telnet ne chiffre pas les communications, la reconstitution du flux TCP dans Wireshark permet de lire l'identifiant (`seed`) et le mot de passe (`dees`) en clair.

<img width="980" height="415" alt="image" src="https://github.com/user-attachments/assets/9ec09f85-129b-4108-b0e5-079300d3bb7f" />

<img width="1732" height="107" alt="image" src="https://github.com/user-attachments/assets/91d37a23-7c7d-4226-ad62-43129827346c" />

<img width="1277" height="801" alt="image" src="https://github.com/user-attachments/assets/e973e3ef-64a4-4d0a-ac22-86909923d32e" />

### 2.1 Empoisonnement du cache DNS local (`www.example.net`)
En interceptant la requête DNS émise par le résolveur local, j'ai renvoyé une fausse réponse DNS forgée avant le serveur légitime. Le cache du résolveur enregistre alors l'adresse IP de l'attaquant pour le domaine `www.example.net`, ce qui redirige les requêtes suivantes vers la machine malveillante.

<img width="1386" height="507" alt="image" src="https://github.com/user-attachments/assets/31bc3e70-35e3-4da5-af6e-1c7efb34d24c" />

### 3.2 Impact : indisponibilité du service Telnet pour un utilisateur
Lors de l'envoi massif de paquets TCP SYN avec des adresses IP sources usurpées (attaque SYN Flood), la file d'attente des connexions semi-ouvertes du serveur se retrouve saturée (`SYN_RECV`). Lorsqu'un utilisateur légitime tente ensuite de se connecter en Telnet, le serveur ne peut plus traiter sa demande et la connexion échoue.

<img width="907" height="615" alt="image" src="https://github.com/user-attachments/assets/b3b01aee-c916-44a3-9098-6183ccb570e5" />

<img width="1221" height="807" alt="image" src="https://github.com/user-attachments/assets/f7f03697-b74a-449b-a382-729a31f66de2" />