Amory
Hippolyte
19/12/2024
1TM1


## Identification du problème

Un utilisateur rapporte que certains sites web sont accessibles tandis que d'autres, comme `example.org`, ne le sont pas. L'erreur affichée est :

```
ERR_NAME_NOT_RESOLVED
```

## Collecte des symptômes

### Outils d'investigation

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

## Description du problème

Le problème est probablement dû à une absence d'enregistrement DNS pour `example.org` ou à un cache DNS obsolète.

## Proposition de solution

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