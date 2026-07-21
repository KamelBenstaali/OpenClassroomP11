# Plan d'Action - Projet Big Data "Fruits!"

Ce plan détaille, étape par étape, la marche à suivre pour répondre aux attentes de l'entreprise "Fruits!" et valider la mission de déploiement d'une architecture Big Data.

---

## 🟢 Étape 1 : Préparation de l'Environnement Local
L'objectif est de mettre en place une base de travail saine pour tester notre code sur un petit échantillon avant de payer des serveurs sur le Cloud.

1. **Environnement de développement :**
   - Mise en place de l'environnement virtuel Python (`venv`).
   - Installation de Java (indispensable pour PySpark).
   - Installation des librairies (`pyspark`, `pandas`, `tensorflow`, `pillow`...).
2. **Récupération des données (Kaggle) :**
   - Création du dossier sécurisé `Secrets/` pour stocker la clé d'API Kaggle (ajouté au `.gitignore`).
   - Téléchargement du *Fruits 360 Dataset*.
   - Isolation d'un petit échantillon d'images (ex: 300 images) pour tester localement de manière très rapide.

---

## 🟡 Étape 2 : Amélioration du Script PySpark (Local)
Nous reprenons le notebook de l'alternant (`P8_Notebook_Linux_EMR_PySpark_V1.0.ipynb`) et nous le complétons pour qu'il soit optimisé pour une montée en charge (passage à l'échelle).

1. **Reprise de l'architecture existante :**
   - Chargement des images en `binaryFile`.
   - Utilisation du modèle **MobileNetV2** (sans la couche finale) pour faire du *Transfer Learning*.
   - Utilisation des **Pandas UDF** pour distribuer la featurisation des images de façon performante.
2. **Modification 1 : Le "Broadcast" des poids (Optimisation Cloud) 🚀**
   - **Tâche :** Modifier la méthode de chargement du modèle MobileNetV2.
   - **Action :** Utiliser la fonction `sc.broadcast()` pour diffuser les poids (weights) du modèle depuis le nœud Driver vers les nœuds Workers. Cela évitera de charger et dupliquer lourdement le modèle sur chaque nœud à chaque calcul.
3. **Modification 2 : Réduction de dimension (PCA) 📉**
   - **Tâche :** Réduire la taille du vecteur de sortie.
   - **Action :** Le vecteur de caractéristiques en sortie de MobileNetV2 fait 1280 dimensions. Intégrer une étape `pyspark.ml.feature.PCA` pour identifier les composantes principales, retenir (par ex) 95% de la variance, et réduire drastiquement la dimension de la donnée finale.
4. **Sauvegarde :** Exporter ce résultat intermédiaire sur le disque local en format `.parquet` ou `.csv` (pour validation).

---

## 🟠 Étape 3 : Déploiement et Migration Cloud (AWS)
Une fois le notebook local testé et validé sur l'échantillon, on bascule dans un véritable environnement Big Data distribué.

1. **Stockage sur Amazon S3 :**
   - Uploader le jeu de données complet d'images sur un bucket S3.
   - Préparer un dossier cible sur S3 pour recueillir le résultat de notre PCA.
2. **Configuration du Cluster Amazon EMR :**
   - Lancer un cluster EMR (Elastic MapReduce) avec Spark pré-installé.
   - ⚠️ **Contrainte RGPD :** S'assurer que le cluster et le bucket S3 sont déployés dans une région Européenne (ex: `eu-west-1` en Irlande ou `eu-west-3` à Paris).
3. **Sécurité et Accès (JupyterHub) :**
   - Configurer un tunnel SSH dynamique vers l'instance EC2 maître du cluster EMR.
   - Configurer FoxyProxy pour se connecter en toute sécurité au JupyterHub du cluster.
4. **Exécution Cloud :**
   - Adapter les chemins de lecture/écriture du notebook final (les variables `PATH`) pour pointer vers les URIs du bucket S3 (ex: `s3://mon-bucket/data/`).
   - Lancer le traitement complet distribué sur toutes les images.
   - **⚠️ IMPORTANT :** Résilier et éteindre immédiatement le cluster EMR dès la fin des tests pour éviter la surfacturation.

---

## 🔴 Étape 4 : Préparation de la Soutenance (Livrables)
1. **Dépôt des fichiers finaux :**
   - Le notebook final propre, commenté et contenant bien le PCA et le Broadcast.
   - Preuve du fichier de résultat généré (CSV ou Parquet) stocké sur le Cloud.
2. **Support de Présentation :**
   - Explication vulgarisée du traitement (Extraction de features + PCA).
   - Présentation de l'architecture Cloud choisie (Schéma avec S3, EC2, EMR).
   - Retour critique sur la solution : avantages, coûts et limites de l'approche AWS EMR.
