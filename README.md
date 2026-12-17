# MTH6602 – inscription et classement

Page publique : <https://lab-core.github.io/realtime-routing-competition/>

## Fonctionnement

| Étape | Qui | Fichier |
|---|---|---|
| Une équipe remplit le formulaire de la page, qui ouvre une issue préremplie | Étudiants | `.github/ISSUE_TEMPLATE/inscription.yml` |
| L'Action valide l'issue, ajoute l'équipe, répond et ferme | GitHub Actions (`GITHUB_TOKEN`) | `.github/workflows/inscription.yml` → `data/<saison>/teams.json` |
| Turing génère une clé de déploiement par équipe et vérifie l'accès au dépôt | `poly-bot-math` sur turing (cron) | `data/<saison>/status.json` |
| Turing évalue les tags `<saison>-<n>` (une fois par jour au plus) sur les instances cachées et publie les scores | `poly-bot-math` sur turing (cron) | `data/<saison>/leaderboard.json` |

Aucun token personnel : l'Action utilise le `GITHUB_TOKEN` du dépôt, et turing utilise
la clé SSH de `poly-bot-math` (pousser ici) et une clé de déploiement
par équipe (lire ses tags et y pousser les branches `evaluation/…` des rapports privés).

`teams.json` est écrit uniquement par l'Action, `status.json` et `leaderboard.json`
uniquement par turing, pour éviter les conflits.

## Saisons

`season.json` définit la saison active : identifiant (`hiver-2027`), échéance, inscriptions
ouvertes ou non, soumissions par jour et saisons archivées. Toutes les équipes sont
évaluées sur les mêmes instances cachées et le même objectif. Les saisons passées restent consultables avec `?saison=hiver-2027`.

Nouvelle saison, sur turing :

```bash
python3 ~/mth6602-eval/bin/new_season.py hiver-2028 "Hiver 2028" --deadline 2028-04-14T23:59:00-04:00
```

Fermer les inscriptions : `"registration_open": false` dans `season.json`.

## Surveillance

Turing pousse l'heure de chaque passage **réussi** sur la branche `heartbeat`. L'Action
`heartbeat.yml` (toutes les heures) ouvre une issue `panne` si le dernier passage date de
plus d'une heure, et la ferme au retour de turing.

Alerte Slack (optionnelle) : définir le secret `SLACK_WEBHOOK_URL` du dépôt
(*Settings → Secrets and variables → Actions*) avec l'URL d'un *Incoming Webhook* Slack.
