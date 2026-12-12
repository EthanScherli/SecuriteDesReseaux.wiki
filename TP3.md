### 1.1 Empoisonnement du cache ARP de la victime (Task 1)
Avant l'attaque, un `ping` permet à la victime `A` (`10.9.0.5`) d'apprendre la véritable adresse MAC de `B` (`10.9.0.6` → `02:42:0a:09:00:06`). L'attaquant `M` (`10.9.0.105`) forge ensuite une requête ARP usurpant l'IP de `B` pour associer cette adresse à sa propre MAC (`02:42:0a:09:00:69`).

<img width="1720" height="575" alt="image" src="https://github.com/user-attachments/assets/0a3197fd-d1b4-4c6b-8649-2ac31b734867" />

### 1.2 Interception Man-in-the-Middle sur Telnet (Task 2)
En activant le routage IP (`ip_forward=1`) et en empoisonnant simultanément les caches ARP de `A` et `B`, `M` intercepte tout le trafic. Le protocole Telnet n'étant pas chiffré, la reconstitution du flux TCP dans Wireshark révèle l'identifiant (`seed`) et le mot de passe (`dees`) en clair.


<img width="980" height="415" alt="image" src="https://github.com/user-attachments/assets/9ec09f85-129b-4108-b0e5-079300d3bb7f" />

<img width="1732" height="107" alt="image" src="https://github.com/user-attachments/assets/91d37a23-7c7d-4226-ad62-43129827346c" />

<img width="1277" height="801" alt="image" src="https://github.com/user-attachments/assets/e973e3ef-64a4-4d0a-ac22-86909923d32e" />


### 2.1 Empoisonnement du cache DNS local (`www.example.net`)

<img width="1386" height="507" alt="image" src="https://github.com/user-attachments/assets/31bc3e70-35e3-4da5-af6e-1c7efb34d24c" />

### 3.2 Impact : indisponibilité du service Telnet pour un utilisateur

<img width="907" height="615" alt="image" src="https://github.com/user-attachments/assets/b3b01aee-c916-44a3-9098-6183ccb570e5" />

<img width="1221" height="807" alt="image" src="https://github.com/user-attachments/assets/f7f03697-b74a-449b-a382-729a31f66de2" />



