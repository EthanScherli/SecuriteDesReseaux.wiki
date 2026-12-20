
## Mission 1 - `capture.pcapng`

<img width="1027" height="203" alt="image" src="https://github.com/user-attachments/assets/bd25ce6c-f07e-4abf-aad9-5092fefd7638" />
<img width="1021" height="212" alt="image" src="https://github.com/user-attachments/assets/f6dc7ac1-fab1-4de3-a6b3-07296186b8ca" />
<img width="972" height="142" alt="image" src="https://github.com/user-attachments/assets/d66f6144-4dce-4e75-b335-b17a78637f0c" />

-- wireshark capture.pcapng &

1. **Machines :** `172.16.0.8` (privée) → `64.13.134.52` (publique). `172.16.0.8` commence (`Stream ID 0`, `0 s`).

<img width="1371" height="132" alt="image" src="https://github.com/user-attachments/assets/ea0f129c-17b5-419f-ad52-67bebc059853" />

2. **Action & preuve :** Scan de ports TCP (type SYN) - 1 994 flux d'un paquet de 58 octets vers des ports variés (`443`, `80`, `22`, `3389`…) ; les ports ouverts renvoient 4 paquets faute d'`ACK` final.

<img width="1486" height="595" alt="image" src="https://github.com/user-attachments/assets/35984101-a4e9-4ffc-b85c-4b98912f58c7" />

3. **Ports & durée :** 1 000 ports distincts en 5,14 s. Grace a la commande tshark (version console de wireshark)
4. **Réponses (7/1 000) :**
   - **Ouverts (`SYN,ACK`) :** `22`, `53`, `80` - service actif.
   - **Fermés (`RST`) :** `25`, `70`, `113`, `31337` - aucun service.
   - **Sans réponse (993 ports) :** filtrés ou perdus.
5. **ATT&CK :** **Reconnaissance (`TA0043` / `T1595`)** plutôt que `Discovery` (`TA0007` / `T1046`), car la cible `64.13.134.52` est publique et scannée de l'extérieur.


## D3FEND

**Résultat Offensive Lookup (`T1595`) :**
<img width="1447" height="557" alt="image" src="https://github.com/user-attachments/assets/65f21b72-2b3a-4155-a7a7-a1e5bd38b35a" />


## Mission 2 - Colonial Pipeline

### Étape 1

| Parade (D3FEND) | Tactique | Étape de l'attaque cassée |
|---|---|---|
| **Multi-factor Authentication** | **Harden** | **VPN** : bloque l'accès malgré le mot de passe compromis. |
| **Domain Account Monitoring** | **Detect** | **Initial Access** : alerte lorsqu'un ancien compte VPN se reconnecte. |
| **Broadcast Domain Isolation** | **Isolate** | **Propagation / impact** : cloisonne le réseau IT de l'OT pour éviter l'arrêt de l'oléoduc. |
| **Restore Disk Image** | **Restore** | **Chiffrement** : redémarrer sans payer. |


### Étape 2 — Comparaison avec le graphe MITRE

- **Présentes dans le graphe :**
  - **Multi-factor Authentication** (`Harden`) - authentifie le compte utilisateur.
  - **Account Locking** (`Evict`) - désactive le compte compromis.
- **Manquées :**
  - **Network Node Inventory : **aurait permis d'identifier et de couper le VPN oublié.
  - **Executable Allowlisting** et **Kernel-based Process Isolation** (`Isolate`) - bloquent ou isolent le fichier malveillant avant le chiffrement.
  - **Password Rotation** / **Change Default Password** (`Harden`), **Administrative Network Activity Analysis** (`Detect`), **Directional Network Link** et **IO Port Restriction** (`Isolate`).
- **Absente du graphe MITRE :**
  - **Restore Disk Image** (`Restore`) : absente du graphe, redémarrer sans payer la rançon.
  - **Domain Account Monitoring** et **Broadcast Domain Isolation** : absents du graphe aussi.
