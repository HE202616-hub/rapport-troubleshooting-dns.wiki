# Troubleshooting DHCP

- **Auteur(s) :** Neil Graux
- **Date :** 25 novembre 2026
- **Usage des IAGs :** Utilisation de Gemini uniquement pour la structuration et la mise en forme du rapport 

---

## 1. Bug Report

### Description du système
* **Environnement :** VMware Workstation exécutant GNS3 (`GNS3-Admin-I-2024`).
* **Topologie (`192.168.0.0/24`) :**
  * `dhcp` (`192.168.0.1`) : Serveur Linux (ISC DHCP Server `4.4.1`).
  * `resolver` (`192.168.0.2`) : Serveur DNS récursif (BIND9 `named`).
  * `soa` (`192.168.0.3`) : Serveur DNS autoritaire (BIND9 `named`) pour `woodytoys.lab` et `0.168.192.in-addr.arpa`.
  * `atelier` (`192.168.0.10`) et `direction` (`192.168.0.11`) : Clients Ubuntu `20.04.1` (`dig` `9.18.28`).
  * Services cibles : `www.woodytoys.lab` (`192.168.0.4`) et `mail.woodytoys.lab` (`192.168.0.5`).

### Circonstances de reproduction
1. Démarrer la topologie GNS3 et ouvrir un terminal sur `atelier`.
2. Vérifier l'obtention d'un bail DHCP.
3. Tester la résolution directe (`dig www.woodytoys.lab`) puis inverse (`dig -x 192.168.0.4`).

### Bug observé vs comportement attendu
* **Attendu :** Attribution automatique de l'IP (`192.168.0.10/24`) et du DNS (`192.168.0.2`) via DHCP, puis résolutions directe et inverse aboutissant avec `status: NOERROR`.
* **Observé :**
  1. Aucune adresse IP attribuée par DHCP (`DHCP Discover` sans réponse).
  2. Après relance du DHCP, `dig www.woodytoys.lab` renvoie `status: REFUSED`.
  3. Après correction du refus, `dig www.woodytoys.lab` expire et renvoie `status: SERVFAIL`.
  4. Après rétablissement de la résolution directe, `dig -x 192.168.0.4` renvoie `status: NXDOMAIN`.

---

## 2. Collecte des symptômes

### Outil 1 : Wireshark (`atelier eth0 to Switch Ethernet1`)
* **Paramètres :** Capture sur `eth0` avec le filtre `dhcp || dns`.
* **Output attendu :** Cycle DHCP complet (**DORA** : `Discover`, `Offer`, `Request`, `ACK`) suivi de réponses DNS valides aux requêtes `A` et `PTR`.
* **Output obtenu :**
<img width="820" height="458" alt="Capture d&#39;écran 2026-11-22 135800" src="https://github.com/user-attachments/assets/01ef9fba-aea9-48d2-864e-f182b4bbe251" />

<img width="649" height="97" alt="1" src="https://github.com/user-attachments/assets/a46e55eb-99ae-47e6-8ba7-05b3dc580c83" />


* **Déduction :** Le serveur DHCP (`192.168.0.1`) ne répond pas aux broadcasts initiaux. Une fois le DHCP relancé, le bail est attribué, mais `resolver` (`192.168.0.2`) rejette explicitement les requêtes DNS avec `Refused`.

### Outil 2 : `netstat` et lancement de `dhcpd` sur `dhcp` (`192.168.0.1`)
* **Paramètres :** Exécution de `dhcpd` puis `netstat -tulnp` sur `root@dhcp`.
* **Output attendu :** `dhcpd` écoute sur `0.0.0.0:67` (UDP) et traite les requêtes clientes.
* **Output obtenu :**

<img width="332" height="266" alt="Capture d&#39;écran 2026-11-22 113802" src="https://github.com/user-attachments/assets/d8a18dc6-fcc8-445f-bb87-eae4673d5541" />

* **Déduction :** Le processus `791/dhcpd` verrouille déjà le port UDP `67`, mais il est figé et ne traite plus les paquets entrants.

### Outil 3 : `dig` sur `atelier` (`192.168.0.10`)
* **Paramètres :** Exécution de `dig www.woodytoys.lab`, `dig @192.168.0.3 www.woodytoys.lab` et `dig -x 192.168.0.4` sur `root@atelier`.
* **Output attendu :** `status: NOERROR` (`flags: qr rd ra`) avec l'IP ou le nom d'hôte dans `ANSWER SECTION`.
* **Déduction :** Le résolveur active la récursion (`ra`) mais échoue en `SERVFAIL` car `soa` (`192.168.0.3`) ne répond pas (`timed out`). Ensuite, pour la requête inverse, `resolver` répond lui-même `NXDOMAIN` avec autorité sur `168.192.IN-ADDR.ARPA.` sans interroger `soa`.

### Outil 4 : `ip a` et `netstat` sur `soa` (`192.168.0.3`)
* **Paramètres :** Exécution de `ip a` et `netstat -tulnp` sur `root@soa`.
* **Output attendu :** `eth0` configurée en `192.168.0.3/24` et `named` en écoute sur `192.168.0.3:53` avec `Recv-Q` à `0`.

* **Déduction :** L'interface réseau est active, mais le processus `835/named` est bloqué : sa file UDP (`Recv-Q`) sature à `960` et `2880` octets sans dépiler les requêtes.

### Outil 5 : `ps aux` (`resolver`) et `named-checkzone` (`soa`)
* **Paramètres :** `ps aux | grep named` sur `root@resolver` et `named-checkzone 0.168.192.in-addr.arpa /etc/bind/woodytoys-reverse.lab` sur `root@soa`.
* **Output attendu :** `named` lit `/etc/bind/named.conf` par défaut et la zone inverse de `soa` est syntaxiquement valide (`OK`).
* **Déduction :** La zone inverse sur `soa` est valide (`OK` et enregistrement `4 IN PTR www.woodytoys.lab.` présent) ; le rejet `NXDOMAIN` provient donc uniquement de `resolver`.

---

## 3. Identification et description du problème

### Hypothèses
1. **DHCP (`192.168.0.1`) :** Le processus `791/dhcpd` est bloqué et n'honore plus les requêtes UDP `67`.
2. **`resolver` (`192.168.0.2`) — `REFUSED` :** Le fichier `/etc/bind/named.conf` restreint `allow-recursion` à un mauvais sous-réseau.
3. **`soa` (`192.168.0.3`) — `SERVFAIL` :** Le processus `835/named` est figé (saturation UDP `Recv-Q`) et provoque les timeouts.
4. **`resolver` — `NXDOMAIN` inverse :** BIND9 intercepte localement `168.192.in-addr.arpa` via sa zone vide RFC 1918 activée par défaut au lieu de transférer vers `soa`.

### Vérification dans les configurations
* **`/etc/bind/named.conf` sur `resolver` :** `allow-recursion` autorise `192.168.1.0/24;` au lieu de `192.168.0.0/24;`, et aucune option `disable-empty-zone` n'est définie pour `168.192.in-addr.arpa`.
* **`/etc/bind/named.conf` et `/etc/bind/woodytoys-reverse.lab` sur `soa` :** Configurations valides (`named-checkconf` et `named-checkzone` sans erreur), confirmant le simple blocage du processus `835/named`.

---

## 4. Proposition de solution

### Changements effectués
1. **Sur `dhcp` (`192.168.0.1`) :** Arrêt forcé (`kill -9 791`) et relance propre de `dhcpd`.
2. **Sur `resolver` (`192.168.0.2`) :**
   * Remplacement de `192.168.1.0/24;` par `192.168.0.0/24;` dans `allow-recursion` (`/etc/bind/named.conf`).
   * Ajout de `disable-empty-zone "168.192.in-addr.arpa";` dans `options` (`/etc/bind/named.conf`).
   * Redémarrage de `named` et purge du cache via `rndc flush`.
3. **Sur `soa` (`192.168.0.3`) :** Arrêt forcé (`kill -9 835`) et redémarrage de `named`.

<img width="389" height="320" alt="Capture d&#39;écran 2026-11-22 115740" src="https://github.com/user-attachments/assets/57aee5e2-e10d-4dd6-9393-b230fa0891f4" />


### Validation de la résolution
Tests exécutés sur `atelier` (`192.168.0.10`) :

```bash
dig www.woodytoys.lab
dig -x 192.168.0.4