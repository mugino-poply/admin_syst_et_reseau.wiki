# Rapport de Debugging

---

## 1. Identification du problème

Depuis la perspective de l'utilisateur, le site principal `http://www.woodytoys.lab` n'est pas accessible directement via cette URL. Cependant, en accédant à `http://www.woodytoys.lab/index.html`, la page d'accueil s'affiche correctement. Cette anomalie suggère un problème dans la configuration des fichiers par défaut du serveur web Apache.

### Outils utilisateurs :
1. **Commande `curl`** :
   - **Commande utilisée** :
     ```bash
     curl http://www.woodytoys.lab
     ```
   - **Output** : Erreur ou absence de contenu affiché.
   - **Commande alternative** :
     ```bash
     curl http://www.woodytoys.lab/index.html
     ```
   - **Output** : Contenu de la page d'accueil affiché correctement.
2. **Commande `ping`** :
   - **Commande utilisée** :
     ```bash
     ping www.woodytoys.lab
     ```
   - **Output** : Le domaine est résolu correctement.

---

## 2. Collecte des symptômes

Pour investiguer le problème, nous avons utilisé les outils suivants :

### a. Logs Apache
- **Outil** : Visualisation des logs Apache.
- **Commande** :
  ```bash
  tail -n 50 /var/log/apache2/error.log
