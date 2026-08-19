# Monitoring et observabilité

Cette étape ajoute la supervision du serveur Debian via le VPN WireGuard.

## Services déployés

- **Node Exporter** : expose les métriques Linux : CPU, RAM, disque et réseau.
- **Prometheus** : collecte les métriques toutes les 15 secondes.
- **Grafana** : affiche les tableaux de bord de supervision.
- **Uptime Kuma** : vérifie la disponibilité des services.

## Accès via VPN

- Grafana : http://10.10.0.1:3000
- Prometheus : http://10.10.0.1:9090
- Uptime Kuma : http://10.10.0.1:3001

Les interfaces sont limitées à l’interface WireGuard `wg0`.

## Vérification

Les cibles Prometheus suivantes sont opérationnelles :

- `prometheus` : UP
- `node-exporter:9100` : UP

Le dashboard Grafana utilisé est **Node Exporter Full**, ID `1860`.

## Démarrage sur Debian

```bash
cd ~/monitoring
docker compose up -d
docker compose ps
