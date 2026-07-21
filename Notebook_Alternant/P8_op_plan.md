# Résumé du Notebook de la Mission (P8_Notebook_Linux_EMR_PySpark_V1.0.ipynb)

Ce fichier résume les différentes étapes et instructions décrites dans le notebook de référence fourni pour le projet.

## 1. Préambule et Objectifs
Le projet s'inscrit dans le cadre de la start-up AgriTech "**Fruits!**" qui souhaite développer une application mobile de reconnaissance de fruits.
* **L'objectif principal** : Mettre en place la première chaîne de traitement de données Big Data incluant du **preprocessing** et de la **réduction de dimension**.
* Le traitement doit être développé en **PySpark** pour être distribué et scalable face à la future augmentation du volume de données.

## 2. Choix Techniques
Deux choix majeurs sont effectués pour répondre à la problématique :
1. **Le calcul distribué (PySpark)** : Utilisation d'Apache Spark pour répartir les calculs lourds de traitement d'images sur plusieurs cœurs (en local) puis plusieurs machines (sur le cloud).
2. **Transfer Learning (MobileNetV2)** : 
   - Au lieu d'entraîner un modèle de zéro (Deep Learning classique), le notebook utilise **MobileNetV2**, un réseau de neurones pré-entraîné très rapide.
   - La dernière couche de classification du modèle est retirée pour ne conserver que l'avant-dernière couche, qui agit comme un **extracteur de caractéristiques (Feature Extractor)** et produit un vecteur réduit de taille `(1, 1, 1280)`.

## 3. Déploiement en Local (Phase 1)
Avant de lancer le calcul sur un cluster coûteux, le code est d'abord testé localement :
* **Dépendances** : Installation de `pyspark`, `pandas`, `tensorflow`, `pillow`, `pyarrow`.
* **Chargement des données** : Les images sont lues par PySpark en format `binaryFile`.
* **Création des Labels** : Le nom du fruit (label) est extrait directement à partir du nom du dossier parent de chaque image via une manipulation du chemin d'accès (`path`).
* **Featurisation** : Le point central est l'utilisation des **Pandas UDF (User Defined Functions)** de PySpark pour distribuer le travail de TensorFlow sur toutes les images de façon très optimisée.
* **Sauvegarde** : Les résultats (chemins, labels et vecteurs de caractéristiques) sont sauvegardés au format `.parquet`.

## 4. Déploiement sur le Cloud AWS (Phase 2)
C'est l'objectif final du projet : porter le code local sur une infrastructure Big Data cloud.
* **Stockage (S3)** : Les données brutes et les résultats finaux `.parquet` sont stockés sur Amazon S3.
* **Calcul (Amazon EMR)** : Un cluster EMR (Elastic MapReduce) est configuré pour exécuter Spark.
* **Accès Sécurisé** : Mise en place d'un tunnel SSH dynamique et configuration de FoxyProxy pour accéder en toute sécurité à l'interface JupyterHub et au Serveur d'Historique Spark hébergés sur le cluster EMR.
* Le code utilisé sur le cloud est presque identique au code local, seules les chemins d'accès pointent désormais vers `s3://...` au lieu des dossiers locaux.




# Sommaire :

**1. Préambule**
	1.1 Problématique
	1.2 Objectifs dans ce projet
	1.3 Déroulement des étapes du projet

**2. Choix techniques généraux retenus**
	2.1 Calcul distribué
	2.2 Transfert Learning

**3. Déploiement de la solution en local**
	3.1 Environnement de travail
	3.2 Installation de Spark
	3.3 Installation des packages
	3.4 Import des librairies
	3.5 Définition des PATH pour charger les images et enregistrer les résultats
	3.6 Création de la SparkSession
	3.7 Traitement des données
		3.7.1 Chargement des données
		3.7.2 Préparation du modèle
		3.7.3 Définition du processus de chargement des images et application de leur featurisation à travers l'utilisation de pandas UDF<br />
		3.7.4 Exécution des actions d'extractions de features<br />
      3.8 Chargement des données enregistrées et validation du résultat<br />
**4. Déploiement de la solution sur le cloud**<br />
      4.1 Choix du prestataire cloud : AWS<br />
      4.2 Choix de la solution technique : EMR<br />
      4.3 Choix de la solution de stockage des données : Amazon S3<br />
      4.4 Configuration de l'environnement de travail<br />
      4.5 Upload de nos données sur S3<br />
      4.6 Configuration du serveur EMR<br />
      4.6.1 Étape 1 : Logiciels et étapes<br />
         4.6.1.1 Configuration des logiciels<br />
         4.6.1.2 Modifier les paramètres du logiciel<br />
      4.6.2 Étape 2 : Matériel<br />
      4.6.3 Étape 3 : Paramètres de cluster généraux<br />
         4.6.3.1 Options générales<br />
         4.6.3.2 Actions d'amorçage<br />
      4.6.4 Étape 4 : Sécurité<br />
         4.6.4.1 Options de sécurité<br />
   4.7 Instanciation du serveur<br />
   4.8 Création du tunnel SSH à l'instance EC2 (Maître)<br />
      4.8.1 Création des autorisations sur les connexions entrantes<br />
      4.8.2 Création du tunnel ssh vers le Driver<br />
      4.8.3 Configuration de FoxyProxy<br />
      4.8.4 Accès aux applications du serveur EMR via le tunnel ssh<br />
   4.9 Connexion au notebook JupyterHub<br />
   4.10 Exécution du code<br />
      4.10.1 Démarrage de la session Spark<br />
      4.10.2 Installation des packages<br />
      4.10.3 Import des librairies<br />
      4.10.4 Définition des PATH pour charger les images et enregistrer les résultats<br />
      4.10.5 Traitement des données<br />
         4.10.5.1 Chargement des données<br />
         4.10.5.2 Préparation du modèle<br />
         4.10.5.3 Définition du processus de chargement des images<br />
                     et application de leur featurisation à travers l'utilisation de pandas UDF<br />
         4.10.5.4 Exécutions des actions d'extractions de features<br />
      4.10.6 Chargement des données enregistrées et validation du résultat<br />
   4.11 Suivi de l'avancement des tâches avec le Serveur d'Historique Spark<br />
   4.12 Résiliation de l'instance EMR<br />
   4.13 Cloner le serveur EMR (si besoin)<br />
   4.14 Arborescence du serveur S3 à la fin du projet<br />
**5. Conclusion**
