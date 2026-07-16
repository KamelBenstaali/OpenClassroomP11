# Utilisation de la nouvelle clé d'API Kaggle (Token)

Kaggle a mis à jour son système d'authentification. L'ancien fichier `kaggle.json` est désormais remplacé par un simple **Token d'API** (une chaîne de caractères).

Voici les deux manières d'utiliser ce token pour pouvoir télécharger des données via l'outil en ligne de commande Kaggle :

## Méthode 1 : Utiliser une variable d'environnement (Recommandé pour des scripts ponctuels)

Vous pouvez définir votre token directement comme variable d'environnement dans votre terminal avant de lancer une commande Kaggle.

```bash
export KAGGLE_API_TOKEN=VOTRE_TOKEN_ICI
```
*(Exemple avec le token : `export KAGGLE_API_TOKEN=KGAT_37f41e...`)*

Une fois cette variable exportée, le client Kaggle fonctionnera automatiquement pour la session en cours.

## Méthode 2 : Enregistrer le token dans un fichier (Configuration permanente)

Si vous souhaitez que le client Kaggle lise automatiquement votre token à chaque fois sans avoir à l'exporter manuellement, vous pouvez le sauvegarder dans le dossier caché `~/.kaggle/`.

Exécutez cette suite de commandes dans votre terminal en remplaçant par votre propre token :

```bash
# Créer le dossier .kaggle, enregistrer le token dans un fichier access_token, et restreindre les permissions
mkdir -p ~/.kaggle && echo VOTRE_TOKEN_ICI > ~/.kaggle/access_token && chmod 600 ~/.kaggle/access_token
```

## Tester le bon fonctionnement

Une fois l'une de ces deux méthodes appliquée, vous pouvez tester que tout fonctionne correctement avec une commande basique, par exemple :

```bash
# Lister les compétitions pour vérifier l'accès
kaggle competitions list

# Ou pour notre projet, télécharger les images :
kaggle datasets download -d moltean/fruits
```
