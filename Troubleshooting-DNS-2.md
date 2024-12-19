Amory
Hippolyte
19/12/2024
1TM1


## Identification du problème

Un utilisateur signale qu'il ne peut pas envoyer d'e-mails via `mutt`. Le message d'erreur indique :

```
Temporary failure in name resolution
```

## Collecte des symptômes

### Outils d'investigation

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

## Description du problème

L'erreur est liée à un dysfonctionnement du service de résolution DNS local (`systemd-resolved`). Les logs montrent une incapacité à atteindre les serveurs DNS.

## Proposition de solution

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