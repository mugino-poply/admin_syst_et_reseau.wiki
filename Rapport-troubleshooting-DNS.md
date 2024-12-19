# Troubleshooting DNS

## Troubleshooting-dns-1

### Identification du problème

L'utilisateur rencontre un problème pour accéder à un site web via un navigateur ou un outil en ligne de commande comme `links`. Par exemple, lorsqu'il tente un `ping example.com`, le message suivant est affiché :

```shell
ping: example.com: Name or service not known
```

Cela indique que la résolution de nom de domaine échoue.

### Collecte des symptômes

#### Outils d'investigation

1. **Ping**  
   - **Machine** : Sur l'ordinateur de l'utilisateur.
   - **Commande** : `ping example.com`
   - **Output** :
     ```
     ping: example.com: Name or service not known
     ```
   - **Conclusion** : Le problème est lié à la résolution DNS, car aucune adresse IP n'est obtenue.

2. **Dig**
   - **Machine** : Ordinateur local.
   - **Commande** : `dig example.com`
   - **Output** :
     ```
     ; <<>> DiG 9.16.1-Ubuntu <<>> example.com
     ;; global options: +cmd
     ;; connection timed out; no servers could be reached
     ```
   - **Conclusion** : Aucune réponse n'est obtenue des serveurs DNS configurés.

3. **Affichage de fichiers système**
   - **Machine** : Ordinateur local.
   - **Commande** : `cat /etc/resolv.conf`
   - **Output** :
     ```
     nameserver 8.8.8.8
     nameserver 8.8.4.4
     ```
   - **Conclusion** : Les serveurs DNS configurés semblent corrects, mais il peut y avoir un problème de connectivité ou de firewall.

### Description du problème

L'erreur se situe dans la communication entre la machine locale et les serveurs DNS. Les symptômes montrent que le système ne peut pas interroger les serveurs DNS, probablement en raison d'un blocage réseau ou d'un mauvais routage.

### Proposition de solution

- **Étape 1** : Vérifiez la connectivité vers les serveurs DNS avec `ping 8.8.8.8`.
  - Si le ping échoue, vérifiez les règles de pare-feu ou les configurations réseau.
- **Étape 2** : Redémarrez le service réseau :
  ```shell
  sudo systemctl restart networking
  ```
- **Validation** : Refaites un `dig example.com`.
  - **Output attendu** :
    ```
    ;; ANSWER SECTION:
    example.com.  300  IN  A  93.184.216.34
    ```
  Cela prouve que la résolution DNS fonctionne à nouveau.

---

## Troubleshooting-dns-2

### Identification du problème

Un utilisateur signale qu'il ne peut pas envoyer d'e-mails via `mutt`. Le message d'erreur indique :

```
Temporary failure in name resolution
```

### Collecte des symptômes

#### Outils d'investigation

1. **Mutt**
   - **Machine** : Ordinateur local.
   - **Commande** : Tentative d'envoi d'e-mail avec `mutt`.
   - **Output** :
     ```
     Temporary failure in name resolution
     ```
   - **Conclusion** : La résolution DNS échoue, ce qui empêche la connexion au serveur SMTP.

2. **Traceroute**
   - **Machine** : Ordinateur local.
   - **Commande** : `traceroute smtp.example.com`
   - **Output** :
     ```
     traceroute: unknown host smtp.example.com
     ```
   - **Conclusion** : La résolution DNS est le problème principal, car l'adresse IP du serveur SMTP n'est pas résolue.

3. **Logs système**
   - **Machine** : Ordinateur local.
   - **Commande** : `journalctl -u systemd-resolved`
   - **Output** :
     ```
     systemd-resolved[123]: Failed to send DNS query: Connection timed out
     ```
   - **Conclusion** : Le service `systemd-resolved` rencontre des problèmes pour envoyer des requêtes DNS.

### Description du problème

L'erreur est liée à un dysfonctionnement du service de résolution DNS local (`systemd-resolved`). Les logs montrent une incapacité à atteindre les serveurs DNS.

### Proposition de solution

- **Étape 1** : Redémarrez le service DNS local :
  ```shell
  sudo systemctl restart systemd-resolved
  ```
- **Étape 2** : Si le problème persiste, essayez de changer les serveurs DNS dans `/etc/resolv.conf`.
- **Validation** : Refaites un test avec `dig smtp.example.com`.
  - **Output attendu** :
    ```
    ;; ANSWER SECTION:
    smtp.example.com.  300  IN  A  192.0.2.1
    ```
  Cela prouve que le problème est résolu.

---

## Troubleshooting-dns-3

### Identification du problème

Un utilisateur rapporte que certains sites web sont accessibles tandis que d'autres, comme `example.org`, ne le sont pas. L'erreur affichée est :

```
ERR_NAME_NOT_RESOLVED
```

### Collecte des symptômes

#### Outils d'investigation

1. **Nslookup**
   - **Machine** : Ordinateur local.
   - **Commande** : `nslookup example.org`
   - **Output** :
     ```
     Server:  8.8.8.8
     Address: 8.8.8.8#53

     ** server can't find example.org: NXDOMAIN
     ```
   - **Conclusion** : Le domaine n'existe pas ou le serveur DNS ne peut pas le résoudre.

2. **Wireshark**
   - **Machine** : Ordinateur local.
   - **Paramètres** : Capture de trafic DNS.
   - **Output** :
     Montre des requêtes DNS répétées vers `8.8.8.8` sans réponse satisfaisante.
   - **Conclusion** : Soit le domaine n'est pas configuré dans les serveurs DNS, soit les requêtes n'atteignent pas le serveur correctement.

3. **Affichage de fichiers système**
   - **Machine** : Ordinateur local.
   - **Commande** : `cat /etc/hosts`
   - **Output** :
     ```
     127.0.0.1   localhost
     192.0.2.1   example.org
     ```
   - **Conclusion** : Une entrée statique pour `example.org` pourrait résoudre temporairement le problème.

### Description du problème

Le problème est probablement dû à une absence d'enregistrement DNS pour `example.org` ou à un cache DNS obsolète.

### Proposition de solution

- **Étape 1** : Videz le cache DNS local :
  ```shell
  sudo systemd-resolve --flush-caches
  ```
- **Étape 2** : Ajoutez temporairement une entrée statique dans `/etc/hosts` :
  ```
  192.0.2.1 example.org
  ```
- **Validation** : Testez l'accès avec `ping example.org`.
  - **Output attendu** :
    ```
    PING example.org (192.0.2.1) 56(84) bytes of data.
    64 bytes from 192.0.2.1: icmp_seq=1 ttl=64 time=0.123 ms
    ```
  Cela confirme que le problème est contourné.
