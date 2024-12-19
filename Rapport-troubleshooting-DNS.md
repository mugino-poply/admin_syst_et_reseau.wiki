
# Troubleshooting DNS

## Identification du problème

### Description utilisateur
L'utilisateur rencontre des difficultés à accéder à certains sites ou à envoyer/recevoir des emails. Voici quelques symptômes observés :

1. **Ping** : Le site ne répond pas.
   ```bash
   ping www.example.com
   ```
   **Output** :
   ```text
   ping: www.example.com: Name or service not known
   ```

2. **Test avec `links` (navigateur en ligne de commande)** :
   ```bash
   links www.example.com
   ```
   **Output** :
   ```text
   Unable to retrieve the URL: www.example.com
   ```

3. **Email (`mutt`)** : Impossible de récupérer ou d’envoyer des emails :
   ```bash
   mutt -f imap://imap.example.com
   ```
   **Output** :
   ```text
   Connection failed: Host not found
   ```

En résumé, le problème semble lié à une erreur de résolution DNS.

---

## Collecte des symptômes

### Objectif
Utiliser des outils réseau pour diagnostiquer la panne et collecter des informations utiles.

### Liste des outils et résultats

#### 1. **Wireshark**
- **Machine utilisée** : Client local où le problème se manifeste.
- **Commandes et paramètres** :
  - Capture des paquets en filtrant le DNS : `dns`
- **Screenshot** : *(Inclure une capture d’écran du trafic DNS montrant des erreurs ou des requêtes non résolues.)*
- **Analyse** :
  - On observe des requêtes DNS envoyées, mais aucune réponse.
  - Cela indique un problème au niveau du serveur DNS ou du chemin réseau vers celui-ci.

#### 2. **Ping**
- **Machine utilisée** : Client local.
- **Commandes et paramètres** :
   ```bash
   ping 8.8.8.8
   ```
- **Output** :
   ```text
   PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
   64 bytes from 8.8.8.8: icmp_seq=1 ttl=117 time=15.1 ms
   ```
- **Analyse** :
  - Le ping vers une IP fonctionne, donc la connectivité réseau n’est pas coupée.
  - Cela exclut un problème physique ou d'accès internet global.

#### 3. **Traceroute**
- **Machine utilisée** : Client local.
- **Commandes et paramètres** :
   ```bash
   traceroute www.example.com
   ```
- **Output** :
   ```text
   traceroute to www.example.com (93.184.216.34), 30 hops max, 60 byte packets
   1  router.local (192.168.1.1)  1.123 ms  1.098 ms  1.059 ms
   ...
   *  *  *  Request timed out
   ```
- **Analyse** :
  - Le traceroute échoue avant d’atteindre le serveur DNS, ce qui suggère un problème sur le chemin.

#### 4. **`dig` / `nslookup`**
- **Machine utilisée** : Client local.
- **Commandes et paramètres** :
   ```bash
   dig www.example.com
   ```
- **Output** :
   ```text
   ; <<>> DiG 9.16.1-Ubuntu <<>> www.example.com
   ;; global options: +cmd
   ;; connection timed out; no servers could be reached
   ```
- **Analyse** :
  - Aucun serveur DNS ne répond aux requêtes.

#### 5. **Netstat**
- **Machine utilisée** : Client local.
- **Commandes et paramètres** :
   ```bash
   netstat -rn
   ```
- **Output** :
   ```text
   Kernel IP routing table
   Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
   0.0.0.0         192.168.1.1     0.0.0.0         UG        0 0          0 eth0
   ```
- **Analyse** :
  - Les routes réseau semblent correctes.

#### 6. **Affichage de logs système**
- **Machine utilisée** : Client local.
- **Commandes et paramètres** :
   ```bash
   cat /var/log/syslog | grep "dns"
   ```
- **Output** :
   ```text
   Dec 19 10:23:45 client dnsmasq[12345]: failed to query servers: SERVFAIL
   ```
- **Analyse** :
  - Les logs confirment que le serveur DNS ne répond pas ou est mal configuré.

---

## Description du problème

### Localisation de l'erreur
L'erreur semble se situer au niveau de la résolution DNS :
- Soit le serveur DNS configuré est injoignable.
- Soit une mauvaise configuration du client (fichier `/etc/resolv.conf` ou autre) empêche une résolution correcte.

### Lien avec les symptômes
- **Symptôme principal** : Pas de résolution de noms de domaine.
- **Cause possible** : Le serveur DNS configuré (ex. 192.168.1.1) est inaccessible ou mal configuré.

---

## Proposition de solution

### Étapes pour corriger le problème

1. **Vérifier la configuration DNS locale** :
   ```bash
   cat /etc/resolv.conf
   ```
   **Action** : Si le serveur DNS n’est pas celui attendu (ex. 8.8.8.8 pour Google), le mettre à jour :
   ```bash
   echo "nameserver 8.8.8.8" > /etc/resolv.conf
   ```

2. **Tester avec un autre serveur DNS** :
   - Par exemple, utiliser les DNS publics de Cloudflare :
     ```bash
     echo "nameserver 1.1.1.1" > /etc/resolv.conf
     ```

3. **Redémarrer les services réseau** :
   ```bash
   systemctl restart networking
   ```

4. **Valider les corrections** :
   - **Ping d’un domaine** :
     ```bash
     ping www.example.com
     ```
     **Output attendu** :
     ```text
     PING www.example.com (93.184.216.34) 56(84) bytes of data.
     64 bytes from 93.184.216.34: icmp_seq=1 ttl=117 time=12.1 ms
     ```
   - **Requête DNS** :
     ```bash
     dig www.example.com
     ```
     **Output attendu** :
     ```text
     ;; ANSWER SECTION:
     www.example.com.    3600    IN  A   93.184.216.34
     ```

### Validation finale
Une fois que le ping et `dig` retournent des résultats corrects, le problème est considéré comme résolu.

---

## Conclusion

Ce guide explique étape par étape comment diagnostiquer et résoudre un problème lié au DNS. En cas de doute, n’hésitez pas à partager vos résultats avec vos collègues ou à consulter des forums pour obtenir une aide supplémentaire !