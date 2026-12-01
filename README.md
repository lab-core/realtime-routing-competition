# MTH6602 – inscription et classement

Page publique : <https://lab-core.github.io/mth6602-leaderboard/>

## Fonctionnement

| Étape | Qui | Fichier |
|---|---|---|
| Une équipe remplit le formulaire de la page, qui ouvre une issue préremplie | Étudiants | `.github/ISSUE_TEMPLATE/inscription.yml` |
| L'Action valide l'issue, attribue une variante, ajoute l'équipe, répond et ferme | GitHub Actions (`GITHUB_TOKEN`) | `.github/workflows/inscription.yml` → `data/teams.json` |
| Turing génère une clé de déploiement par équipe et vérifie l'accès au dépôt | `poly-bot-math` sur turing (cron) | `data/status.json` |
| Turing évalue les tags `submit-*` sur les instances cachées et publie les scores | `poly-bot-math` sur turing (cron) | `data/leaderboard.json` |

Aucun token personnel : l'Action utilise le `GITHUB_TOKEN` du dépôt, et turing utilise
la clé SSH de `poly-bot-math` (pousser ici) et une clé de déploiement en lecture seule
par équipe (lire son dépôt privé).

`data/teams.json` est écrit uniquement par l'Action, `data/status.json` et
`data/leaderboard.json` uniquement par turing, pour éviter les conflits.

Les variantes sont définies dans `data/variants.json` (attribuées à tour de rôle).
