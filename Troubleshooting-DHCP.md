# Troubleshooting DHCP et DNS — Infrastructure WoodyToys

- **Auteur :** Neil Graux
- **Date de publication :** 25 novembre 2026
- **Usage des IAGs :** Utilisation de Gemini uniquement pour la reformulation et la mise en forme du rapport.

---

## 1. Bug Report

### Description du système
L'infrastructure tourne sous VMware Workstation via GNS3 (`GNS3-Admin-I-2024`) sur le sous-réseau `192.168.0.0/24`. Elle comprend trois serveurs Linux : un serveur DHCP (`dhcp` en `192.168.0.1`, ISC DHCP `4.4.1`), un résolveur DNS récursif (`resolver` en `192.168.0.2`, BIND9) et un serveur DNS autoritaire (`soa` en `192.168.0.3`, BIND9) hébergeant les zones directe `woodytoys.lab` et inverse `0.168.192.in-addr.arpa`. Deux postes clients Ubuntu `20.04.1` (`atelier` en `.10` et `direction` en `.11`) testent l'accès aux services internes `www.woodytoys.lab` (`.4`) et `mail.woodytoys.lab` (`.5`).

### Circonstances de reproduction
Après le démarrage des machines dans GNS3, on ouvre un terminal sur le client `atelier` pour vérifier l'attribution automatique d'une adresse IP par DHCP, puis on lance `dig www.woodytoys.lab` et `dig -x 192.168.0.4` afin de tester les résolutions directe et inverse.

### Bug observé par rapport au comportement attendu
Normalement, le client reçoit automatiquement son bail IP (`192.168.0.10/24`) et son résolveur (`192.168.0.2`) via DHCP, puis résout les noms directs et inverses avec un statut `NOERROR`. En pratique, quatre blocages successifs apparaissent :
1. Le client n'obtient aucune adresse IP (`DHCP Discover` sans réponse).
2. Après relance du DHCP, `dig www.woodytoys.lab` renvoie `status: REFUSED`.
3. Après activation de la récursion, la requête expire et renvoie `status: SERVFAIL`.
4. Une fois la résolution directe rétablie, `dig -x 192.168.0.4` échoue avec `status: NXDOMAIN`.

---

## 2. Collecte des symptômes

### Outil 1 : Wireshark (`atelier eth0 to Switch Ethernet1`)
Une capture sur `eth0` avec le filtre `dhcp || dns` devait montrer un cycle DHCP complet (Discover, Offer, Request, ACK) suivi de réponses DNS valides.

<img width="820" height="458" alt="Capture d'écran 2026-11-22 135800" src="https://github.com/user-attachments/assets/01ef9fba-aea9-48d2-864e-f182b4bbe251" />

<img width="649" height="97" alt="1" src="https://github.com/user-attachments/assets/a46e55eb-99ae-47e6-8ba7-05b3dc580c83" />

La première capture révèle que le client diffuse des `DHCP Discover` en boucle sans réponse de `192.168.0.1`. Sur la seconde capture, prise après redémarrage du DHCP, le bail `192.168.0.10` est bien attribué, mais `resolver` (`192.168.0.2`) rejette immédiatement les requêtes DNS avec `Refused`.

### Outil 2 : `netstat` et lancement de `dhcpd` sur `dhcp` (`192.168.0.1`)
Sur `root@dhcp`, j'ai tenté de lancer `dhcpd` puis vérifié les ports ouverts avec `netstat -tulnp`, où le daemon doit normalement écouter et traiter le port UDP `67`.

<img width="332" height="266" alt="Capture d'écran 2026-11-22 113802" src="https://github.com/user-attachments/assets/d8a18dc6-fcc8-445f-bb87-eae4673d5541" />

La console indique `There's already a DHCP server running` et `netstat` montre que le processus `791/dhcpd` occupe déjà `0.0.0.0:67`. Le service est donc actif mais son processus est figé.

### Outil 3 : `dig` sur `atelier` (`192.168.0.10`)
Depuis `root@atelier`, j'ai exécuté `dig www.woodytoys.lab`, `dig @192.168.0.3 www.woodytoys.lab` et `dig -x 192.168.0.4`, en attendant chaque fois `status: NOERROR` (`flags: qr rd ra`). Après déblocage de la récursion sur `resolver`, le drapeau `ra` apparaît mais la requête échoue en `SERVFAIL` tandis qu'un test direct vers `192.168.0.3` expire (`timed out`). Pour la requête inverse `dig -x 192.168.0.4`, `resolver` répond lui-même `NXDOMAIN` avec autorité sur `168.192.IN-ADDR.ARPA.` sans interroger `soa`.

### Outil 4 : `ip a` et `netstat` sur `soa` (`192.168.0.3`)
Sur `root@soa`, `ip a` confirme que `eth0` possède bien l'IP `192.168.0.3/24`, mais `netstat -tulnp` montre que le processus `835/named` est bloqué : sa file de réception UDP (`Recv-Q`) sature à `960` et `2880` octets au lieu de rester à `0`.

### Outil 5 : `ps aux` (`resolver`) et `named-checkzone` (`soa`)
La commande `ps aux | grep named` sur `resolver` confirme que le service lit `/etc/bind/named.conf` par défaut. Sur `soa`, `named-checkzone 0.168.192.in-addr.arpa /etc/bind/woodytoys-reverse.lab` retourne `OK` avec l'enregistrement `4 IN PTR www.woodytoys.lab.` bien présent : le rejet `NXDOMAIN` vient donc uniquement de `resolver`.

---

## 3. Identification et description du problème

### Hypothèses formulées
1. **DHCP (`192.168.0.1`) :** Le processus `791/dhcpd` est figé et ne traite plus les requêtes UDP `67`.
2. **`resolver` (`192.168.0.2`) — `REFUSED` :** L'ACL `allow-recursion` dans `/etc/bind/named.conf` n'autorise pas le sous-réseau des clients.
3. **`soa` (`192.168.0.3`) — `SERVFAIL` :** Le processus `835/named` est bloqué (saturation de `Recv-Q`) et provoque les timeouts.
4. **`resolver` — `NXDOMAIN` inverse :** BIND9 intercepte localement `168.192.in-addr.arpa` via sa zone vide RFC 1918 activée par défaut au lieu de relayer vers `soa`.

### Vérification dans les configurations
L'inspection de `/etc/bind/named.conf` sur `resolver` confirme que `allow-recursion` autorise `192.168.1.0/24;` au lieu de `192.168.0.0/24;`, et qu'aucune directive `disable-empty-zone` ne désactive `168.192.in-addr.arpa`. Sur `soa`, les fichiers de configuration et de zones sont valides (`named-checkconf` et `named-checkzone` sans erreur), confirmant le simple blocage du processus `835/named`.

---

## 4. Proposition de solution

### Changements effectués
1. **Sur `dhcp` (`192.168.0.1`) :** Arrêt forcé du processus bloqué (`kill -9 791`) et relance de `dhcpd`.
2. **Sur `resolver` (`192.168.0.2`) :** Remplacement de `192.168.1.0/24;` par `192.168.0.0/24;` dans `allow-recursion` (`/etc/bind/named.conf`), ajout de `disable-empty-zone "168.192.in-addr.arpa";` dans `options`, redémarrage de `named` et purge du cache via `rndc flush`.
3. **Sur `soa` (`192.168.0.3`) :** Arrêt forcé du processus gelé (`kill -9 835`) et redémarrage de `named`.

<img width="389" height="320" alt="Capture d'écran 2026-11-22 115740" src="https://github.com/user-attachments/assets/57aee5e2-e10d-4dd6-9393-b230fa0891f4" />

Après redémarrage sur `soa`, `netstat` confirme que la file `Recv-Q` est bien revenue à `0`.

### Validation de la résolution
Les tests relancés depuis le client `atelier` (`192.168.0.10`) :

```bash
dig www.woodytoys.lab
dig -x 192.168.0.4
```

renvoient désormais `status: NOERROR` avec `192.168.0.4` pour la résolution directe et `www.woodytoys.lab.` pour la résolution inverse, validant le bon fonctionnement complet de l'infrastructure.