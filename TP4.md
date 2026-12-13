## Mission 1 - Contournement d'authentification Admin par injection SQL

Sur le formulaire de connexion, la requête SQL construite côté serveur insère directement le texte saisi sans échappement. En entrant `' OR 1=1 -- ` dans le champ identifiant, la clause `WHERE` devient toujours vraie et permet d'accéder directement au compte administrateur sans connaître le mot de passe.

<img width="1360" height="811" alt="image" src="https://github.com/user-attachments/assets/151eff98-182b-4da9-96eb-1f7fb656a1db" />

## Mission 2 - Extraction de données par injection SQL `UNION`

Sur la barre de recherche vulnérable, après avoir repéré le nombre de colonnes retournées par la requête d'origine, j'ai injecté un `UNION SELECT` pour interroger les tables système et extraire les données sensibles de la base (comptes utilisateurs et mots de passe).

<img width="1461" height="697" alt="image" src="https://github.com/user-attachments/assets/04f703e1-e037-459c-989d-3228550e3196" />

## Mission 3 - Exécution de code arbitraire par XSS Stockée

Dans le formulaire de commentaire, le message envoyé est enregistré en base de données puis affiché tel quel dans l'interface d'administration sans encodage HTML. L'injection d'une balise `<script>` permet alors d'exécuter du code JavaScript dans le navigateur de l'administrateur lorsqu'il consulte la page.

<img width="1169" height="711" alt="image" src="https://github.com/user-attachments/assets/169dca81-ed95-4682-8316-fc0b395dab23" />

## Synthèse des mécanismes et défenses

| Attaque | Mécanisme (qui exécute quoi) | Défense principale |
| :--- | :--- | :--- |
| SQL Injection (Login / UNION) | Le serveur SGBD exécute une instruction SQL modifiée par la saisie utilisateur | Requêtes paramétrées et droits BDD minimaux |
| XSS Stockée (Admin) | Le navigateur de la victime (admin) exécute du code HTML/JS enregistré en base | Encodage en sortie, CSP et cookies `HttpOnly` |