# Détection d'intrusion

## Suricata

Suricata est un IDS réseau : il analyse le trafic de Debian et produit
des alertes lorsqu'une règle de sécurité correspond à une activité observée.

- Version : Suricata 7
- Interface surveillée : `ens33`
- Réseau Debian : `192.168.230.0/24`
- VPN WireGuard : `10.10.0.0/24`
- Règles : Emerging Threats Open

## Test de détection

Depuis Kali, le scan suivant a été exécuté :

```bash
sudo nmap -sS -sV -p 1-1000 192.168.230.130

Suricata a détecté l'utilisation de Nmap contre le service HTTP Debian.

Preuve : suricata-detection-nmap.txt
