# Projet Big Data Cloud - Startup AgriTech "Fruits!"

## 📖 Contexte du projet
Vous êtes Data Scientist dans une jeune start-up de l'AgriTech nommée **Fruits!**. L'objectif de l'entreprise est de préserver la biodiversité en développant des robots cueilleurs intelligents capables d'appliquer des traitements spécifiques à chaque espèce de fruit.

Le premier grand projet de l'entreprise est de mettre à disposition du grand public une application mobile de classification d'images de fruits. Ce projet consiste à poser les fondations de l'**architecture Big Data** nécessaire pour entraîner ce moteur de classification, en commençant par un environnement local (PySpark) avant un déploiement sur le cloud (**AWS EMR**).

---

## 📂 Structure du projet

Voici l'organisation du dossier de travail :

```text
P11/
│
├── data/                 # Dossier contenant la base de données d'images (ignoré par Git)
│   └── fruits/           # Base Fruits 360 issue de Kaggle
│
├── Détails_mission/      # Documents de cadrage et description de la mission
│
├── Guides/               # Documentation d'aide et notebooks d'expérimentation
│   ├── KaggleKey_Use.md
│   ├── First_steps_PySpark.md
│   └── 01_PySpark_Local_Example.ipynb
│
├── Secrets/              # Dossier ultra sécurisé pour stocker les clés d'API (Kaggle, AWS...)
│   └── access_token      # (Ignoré par Git pour la sécurité)
│
├── requirements.txt      # Liste des dépendances Python du projet
├── .gitignore            # Fichiers et dossiers à ne pas publier sur le dépôt Git
└── ReadME.md             # Ce fichier
```

---

## 🍎 Les Données (Dataset)
Le jeu de données utilisé est le **[Fruits 360 dataset](https://www.kaggle.com/datasets/moltean/fruits)**, disponible sur Kaggle. 
Il s'agit d'un ensemble volumineux (plusieurs Go) contenant des dizaines de milliers d'images de fruits détourées sur fond blanc. 

Les données sont classées dans une arborescence stricte (Dossier `Training` et `Test`), où chaque sous-dossier représente une catégorie de fruit (ex: `apple_6`, `banana`, etc.). Ces sous-dossiers servent de *labels* (étiquettes) pour l'apprentissage automatique supervisé de classification d'images.

---

## 🛠️ Installation & Pré-requis

Pour exécuter ce projet localement avant le déploiement sur le cloud, suivez ces étapes :

### 1. Installation de Java
PySpark nécessite un environnement Java (JVM) pour s'exécuter. Il est recommandé d'utiliser Java 11.
Sur MacOS avec Homebrew :
```bash
brew install openjdk@11
echo 'export JAVA_HOME="/opt/homebrew/opt/openjdk@11/libexec/openjdk.jdk/Contents/Home"' >> ~/.zshrc
source ~/.zshrc
```

### 2. Environnement Virtuel Python
Créez et activez un environnement virtuel, puis installez les dépendances du projet (`pyspark`, `pandas`, `boto3`, `jupyter`...) :
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Téléchargement des données (via Kaggle)
Le dataset étant très lourd, il n'est pas hébergé sur le dépôt Git. Vous devez le télécharger via l'API Kaggle :
1. Placez votre Token API Kaggle dans le dossier `Secrets/access_token`.
2. Lancez le téléchargement depuis la racine du projet :
```bash
export KAGGLE_API_TOKEN="VOTRE_TOKEN_ICI"
mkdir -p data && cd data
kaggle datasets download -d moltean/fruits
# Dézipper le fichier puis supprimer l'archive .zip
```

### 4. Lancement
Une fois les dépendances installées et les données récupérées, lancez l'interface Jupyter pour explorer les notebooks :
```bash
jupyter notebook
```
