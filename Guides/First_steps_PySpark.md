# Installation & configuration de spark
- installation de java 8 ou 11
- pip install pyspark

# utiliser PySpark

## créer une SparkSession
```
from pyspark.sql import SparkSession
# Créer une SparkSession
spark = SparkSession.builder.appName("MonAppSpark").getOrCreate()
```

Ce que fait ce code :
- Il crée une SparkSession, qui est le point d’entrée pour utiliser Spark.

- Le nom de l’application (appName) est utile pour identifier votre job dans l’interface de monitoring de Spark.

- getOrCreate() permet de réutiliser une session existante si elle est déjà créée, ou d’en créer une nouvelle sinon.

## Interroger des données avec Spark SQL

```
from pyspark.sql import SparkSession

# Créer une session Spark
spark = SparkSession.builder.appName("SparkSQLExample").getOrCreate()

# Charger un fichier CSV en DataFrame
df = spark.read.csv("data.csv", header=True, inferSchema=True)

# Exécuter une requête SQL
df.createOrReplaceTempView("data")
result = spark.sql("SELECT region, AVG(revenue) FROM data GROUP BY region")

# Afficher le résultat
result.show()
```

## Faire de l’apprentissage automatique avec MLlib

MLlib, la partie de Spark dédiée au Machine Learning, gère la distribution des calculs sur un cluster pour entraîner des modèles sur des données massives.

```
from pyspark.ml.classification import LogisticRegression
from pyspark.ml.feature import VectorAssembler
from pyspark.sql import SparkSession

# Créer une session Spark
spark = SparkSession.builder.appName("MLlibExample").getOrCreate()

# Charger des données
data = spark.read.csv("data.csv", header=True, inferSchema=True)

# Préparer les données
assembler = VectorAssembler(inputCols=["feature1", "feature2"], outputCol="features")
data = assembler.transform(data)

# Entraîner un modèle de régression logistique
lr = LogisticRegression(labelCol="label", featuresCol="features")
model = lr.fit(data)

# Faire des prédictions
predictions = model.transform(data)
predictions.show()
```





# Comprendre les Transformations et Actions

Plus précisément, les transformations sont les **opérations qui définissent les étapes du DAG**. Elles décrivent comment les **données doivent être modifiées ou transformées**, mais elles ne sont **pas exécutées immédiatemen**t. Chaque transformation crée **un nouveau RDD** (ou Dataframe / Dataset) à partir d'un RDD existant. Et oui, souvenez-vous, un **RDD est immuable et donc non modifiable par une transformation** ! 🤓

Voici quelques exemples de transformations :

- **map**: Applique une fonction à chaque élément du RDD.

- **filter**: Filtre les éléments selon une condition.

- **groupBy**: Regroupe les éléments par clé.

- **join**: Combine deux RDD en fonction d'une clé commune.

Les **actions** sont les opérations qui **déclenchent l'exécution du DAG**. Elles demandent à Spark de calculer un résultat et de le retourner au programme. Les actions ne font pas partie des étapes du DAG, mais elles sont le **point de départ de son exécution**.

Voici quelques exemples d'actions :

- **collect**: Récupère tous les éléments du RDD et les retourne au pilote.

- **count**: Compte le nombre d'éléments du RDD.

- **first**: Récupère le premier élément du RDD.

- **reduce**: Réduit les éléments du RDD en une seule valeur.

- **take**: Récupère les N premiers éléments du RDD.


# Remarque:

Il existe une **règle d'or** très simple et infaillible dans PySpark pour différencier les transformations et les actions. 

Tout dépend de **ce que la fonction te renvoie (le type de retour)** :

**1. La fonction est une TRANSFORMATIONS si...**
**👉 Elle renvoie un nouveau DataFrame (ou un RDD).**
* *Règle :* Les transformations prennent un DataFrame en entrée et ressortent un DataFrame modifié, sans jamais calculer les données à ce moment-là. Elles se contentent d'allonger le DAG.
* *Exemples :* `.map()`, `.select()`, `.filter()`, `.withColumn()`, `.groupBy()`, `.join()`... Si tu affiches le type de retour, ce sera toujours `<class 'pyspark.sql.dataframe.DataFrame'>`.

### 2. La fonction est une ACTION si...
**👉 Elle renvoie une donnée "classique" (Python) OU écrit sur le disque dur.**
* *Règle :* Les actions forcent Spark à exécuter le DAG pour te ramener le résultat final dans ton environnement Python local, ou pour l'écrire dans un fichier.
* *Exemples :*
  * `.count()` (renvoie un nombre entier)
  * `.collect()` (renvoie une liste Python de lignes)
  * `.show()` (renvoie `None` mais affiche le tableau dans ta console)
  * `.write.save()` (écrit un fichier sur le disque)

### 3. La fonction n'est NI L'UN NI L'AUTRE (Fonctions utilitaires) si...
**👉 Elle se contente de manipuler ou d'afficher la configuration / métadonnées sans toucher à la donnée elle-même.**
* *Règle :* Ce sont des outils pour le développeur.
* *Exemples :* 
  * `.printSchema()` (Affiche l'arborescence des colonnes)
  * `.explain()` (Affiche le texte du plan d'exécution du DAG)
  * `spark.sparkContext.setLogLevel("ERROR")` (Modifie une configuration)

**Astuce :** 
Si on peut enchaîner une autre méthode Spark juste derrière (ex: `df.filter(...).select(...)`), alors la première était forcément une transformation ! Si la chaîne s'arrête (ex: `df.count()`), c'était une action.