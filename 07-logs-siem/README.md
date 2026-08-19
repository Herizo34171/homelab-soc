# Logs et SIEM — Loki + Grafana Alloy

Cette étape centralise les logs du serveur Debian dans Grafana.

## Architecture

Logs Debian (`/var/log`) → Grafana Alloy → Loki → Grafana Explore

## Composants

- **Grafana Alloy** lit les fichiers de logs du serveur en lecture seule.
- **Loki** stocke et indexe les logs.
- **Grafana** permet leur recherche avec LogQL.

## Accès

- Loki : `http://10.10.0.1:3100`
- Grafana : `http://10.10.0.1:3000`

## Test validé

Dans Grafana → Explore → Loki, la requête suivante affiche les logs :

```logql
{job="system"}
