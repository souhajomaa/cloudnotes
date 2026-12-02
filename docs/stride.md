# Modèle de menaces STRIDE - CloudNotes

| Flux | STRIDE | Menace | Contre-mesure | TP |
|---|---|---|---|---|
| Client -> API | S | Pas d'authentification | Jeton JWT / OAuth | - |
| API -> SQLite | T | Injection SQL | Requête paramétrée, SAST | 2 |
| API -> S3 | I | Bucket public | ACL privée, Checkov | 6 |
| Pod | E | Conteneur root ou privilégié | Pod Security restricted | 6, 7 |
| Développeur -> GitHub | I | Secret commité | gitleaks sur tout l'historique | 9 |
| Registre -> cluster | T | Image remplacée sous le même tag | Signature cosign + Kyverno | 5, 6 |
| Jenkins | E | Accès au moteur Docker (root) | Agents dédiés, compte Kubernetes limité | 7, 9 |
| Pods -> SIEM | R | Attaque non tracée | Fluent Bit -> Wazuh, corrélation | 8 |
