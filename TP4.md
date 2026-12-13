## Mission 1 - Contournement d'authentification Admin par injection SQL

<img width="1360" height="811" alt="image" src="https://github.com/user-attachments/assets/151eff98-182b-4da9-96eb-1f7fb656a1db" />

## Mission 2 - Extraction de données par injection SQL `UNION`
<img width="1461" height="697" alt="image" src="https://github.com/user-attachments/assets/04f703e1-e037-459c-989d-3228550e3196" />

## Mission 3 - Exécution de code arbitraire par XSS Stockée
<img width="1169" height="711" alt="image" src="https://github.com/user-attachments/assets/169dca81-ed95-4682-8316-fc0b395dab23" />


## Synthèse des mécanismes et défenses

| Attaque | Mécanisme (qui exécute quoi) | Défense principale |
|---|---|---|
| **SQL Injection (Login / UNION)** | Le serveur SGBD exécute une instruction SQL modifiée par la saisie utilisateur. | Requêtes paramétrées + droits BDD minimaux |
| **XSS Stockée (Admin)** | Le navigateur de la victime (admin) exécute du code HTML/JS enregistré en base. | Encodage en sortie + CSP + cookies `HttpOnly` |