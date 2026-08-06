# Réseau et VPN

## UFW

Le pare-feu **UFW** est configuré avec une politique par défaut **deny incoming** afin de bloquer toutes les connexions entrantes non autorisées. L'accès **SSH** est limité exclusivement à l'interface **WireGuard (wg0)**, empêchant toute connexion SSH directe depuis Internet.

## Fail2Ban

**Fail2Ban** est configuré pour protéger le service **SSHD**. Une adresse IP est automatiquement bannie après **3 tentatives de connexion échouées**, limitant les attaques par force brute.

## WireGuard

Un tunnel VPN **WireGuard** est opérationnel entre :

* **Debian** : `10.10.0.1`
* **Kali Linux** : `10.10.0.2`

Après la mise en place des règles UFW, l'accès SSH est autorisé uniquement via ce tunnel VPN, ce qui renforce considérablement la sécurité de l'administration distante.

## CrowdSec

**CrowdSec** est installé en complément de **Fail2Ban** afin d'améliorer la protection du serveur. Contrairement à Fail2Ban, qui réagit uniquement aux attaques observées localement, CrowdSec s'appuie sur le **CrowdSec Central API (CAPI)** et la **threat intelligence communautaire**.

Grâce à cette intelligence collective, CrowdSec peut appliquer des décisions de blocage concernant des adresses IP identifiées comme malveillantes par la communauté, même si elles n'ont pas encore attaqué ce serveur.

Les métriques et les décisions actives sont disponibles dans le fichier **`crowdsec-metrics.txt`**. Lors des tests, plus de **15 000 adresses IP malveillantes** étaient déjà bloquées grâce aux listes de réputation fournies par la communauté.

### Différence entre Fail2Ban et CrowdSec

* **Fail2Ban** : bloque uniquement les adresses IP ayant effectué des tentatives d'attaque détectées localement.
* **CrowdSec** : détecte les attaques locales et bénéficie en plus d'une intelligence collective permettant de bloquer de manière préventive des adresses IP malveillantes connues à l'échelle mondiale.

