## Mission 1 - Regarder le panier d'un autre (IDOR - `A01 Broken Access Control`)

En ouvrant les outils de développement du navigateur (DevTools) dans l'onglet **Storage** (ou **Application**), on voit que l'identifiant du panier (`bid`) est stocké directement côté client. En modifiant simplement cette valeur pour un autre identifiant (par exemple celui d'un autre utilisateur), le serveur renvoie le contenu du panier correspondant sans vérifier s'il appartient bien au compte connecté.

<img width="1710" height="602" alt="image" src="https://github.com/user-attachments/assets/70fade63-1faf-40d9-a9ce-0837417579aa" />

## Mission 2 - Connexion administrateur par brute force

Comme le formulaire de connexion n'applique aucune limitation sur le nombre d'essais ni de blocage temporaire, j'ai utilisé `ffuf` avec un dictionnaire de mots de passe pour tester automatiquement des combinaisons sur le compte administrateur et retrouver son mot de passe.

<img width="830" height="617" alt="image" src="https://github.com/user-attachments/assets/90eba7ca-817f-4c0f-ab05-438ec4981fff" />

## Mission 3 - Passer une commande qui t'enrichit

Sur l'API de gestion du panier, le serveur accepte les quantités négatives envoyées par le client sans vérifier la cohérence du montant. En passant une commande avec une quantité de `-10000` bananes, le total de la commande devient négatif et crédite le portefeuille au lieu de le débiter.

<img width="1073" height="524" alt="image" src="https://github.com/user-attachments/assets/09786461-d7b2-4020-9b60-c1c004082716" />

## Synthèse des mécanismes et défenses (TP5)

| Attaque | Ce qui l'a permise | Défense côté serveur |
| :--- | :--- | :--- |
| Voir le panier d'un autre (IDOR) | Un identifiant `bid` venu du client suffit à accéder à la ressource | Contrôle d'accès par objet à chaque requête (`userId == ownerId`) |
| Connexion admin (Force brute) | Mot de passe faible et absence de limite de tentatives | Politique de mots de passe, rate limiting, MFA |
| Commande truquée (`A06`) | Quantité négative acceptée sans vérification de règle métier | Validation stricte côté serveur (`quantite > 0`, `total >= 0`) |