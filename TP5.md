
## Mission 1 - Regarder le panier d'un autre (IDOR - `A01 Broken Access Control`)

<img width="1710" height="602" alt="image" src="https://github.com/user-attachments/assets/70fade63-1faf-40d9-a9ce-0837417579aa" />

Utilisez les devtools puis allez dans storage

## Mission 2 - Connexion administrateur par brute force
<img width="830" height="617" alt="image" src="https://github.com/user-attachments/assets/90eba7ca-817f-4c0f-ab05-438ec4981fff" />

Utilisation de Ffuf

## Mission 3 - Passer une commande qui t'enrichit
<img width="1073" height="524" alt="image" src="https://github.com/user-attachments/assets/09786461-d7b2-4020-9b60-c1c004082716" />

-10000 bananes


## Synthèse des mécanismes et défenses (TP5)

| Attaque | Ce qui l'a permise | Défense côté serveur |
|---|---|---|
| **Voir le panier d'un autre (IDOR)** | Un identifiant `bid` venu du client suffit à accéder à la ressource. | Contrôle d'accès par objet à chaque requête (`userId == ownerId`) |
| **Connexion admin (Force brute)** | Mot de passe faible + absence de limite de tentatives. | Politique de mots de passe, rate limiting, MFA |
| **Commande truquée (`A06`)** | Quantité négative acceptée sans vérification de règle métier. | Validation stricte côté serveur (`quantité > 0`, `total >= 0`) |