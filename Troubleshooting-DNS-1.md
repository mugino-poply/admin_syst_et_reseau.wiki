Amory
Hippolyte
19/12/2024
1TM1


## Identification du problème

L'utilisateur rencontre un problème pour accéder à un site web via un navigateur ou un outil en ligne de commande comme `links`. Par exemple, lorsqu'il tente un `ping example.com`, le message suivant est affiché :

```shell
ping: example.com: Name or service not known
```

Cela indique que la résolution de nom de domaine échoue.

## Collecte des symptômes

### Outils d'investigation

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

## Description du problème

L'erreur se situe dans la communication entre la machine locale et les serveurs DNS. Les symptômes montrent que le système ne peut pas interroger les serveurs DNS, probablement en raison d'un blocage réseau ou d'un mauvais routage.

## Proposition de solution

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