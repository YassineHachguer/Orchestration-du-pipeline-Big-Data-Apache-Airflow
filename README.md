# Atelier pratique – Pipeline Big Data avec Apache Airflow

## Objectif

Mettre en place un **pipeline Big Data simple** orchestré avec **Apache Airflow**, depuis l’ingestion des données jusqu’à leur exploitation, et observer son exécution via l’interface graphique.

---

## Pipeline Big Data

```
Sources → Ingestion → Data Lake (RAW) → Traitement → Lakehouse (CURATED) → Analytics
```

* **Data Lake (RAW)** : données brutes
* **Traitement** : nettoyage / structuration
* **Data Lakehouse (CURATED)** : données prêtes pour l’analyse
* **Airflow** : orchestration et supervision

---

## Architecture technique

* Apache Airflow (Docker)
* Python (simulation des traitements)
* Système de fichiers local

---

## Structure du projet

```
airflow-bigdata-pipeline/
├── docker-compose.yml
├── dags/
│   └── bigdata_pipeline.py
└── data/
    ├── raw/
    ├── processed/
    └── curated/
```

---

## Déploiement d’Airflow

1. Initialisation (une seule fois) :

```bash
docker-compose run airflow-webserver airflow db init
```

2. Création de l’utilisateur admin :

```bash
docker-compose run airflow-webserver airflow users create \
--username airflow --password airflow \
--firstname Airflow --lastname Admin \
--role Admin --email admin@airflow.local
```

3. Démarrage :

```bash
docker-compose up -d
```

4. Accès interface :

* URL : [http://localhost:8080](http://localhost:8080)
* Login : airflow / airflow

---

## DAG Airflow

Nom du DAG : **bigdata_pipeline_complete**

### Tâches du pipeline

* `ingest` : ingestion des données (Data Lake)
* `validate` : validation des données
* `transform` : transformation Big Data
* `load_lakehouse` : chargement Lakehouse
* `analytics` : exploitation finale

Dépendances :

```
ingest → validate → transform → load_lakehouse → analytics
```

---

## Exécution via l’interface Airflow

### 1. Activation du DAG

![img.png](screens/img.png)

---

### 2. Lancement manuel

* Cliquer sur **Trigger DAG**

![img_1.png](screens/img_1.png)

---

### 3. Vue Graph

![img_2.png](screens/img_2.png)

---

### 4. Suivi de l’exécution

* Vert : succès
* Rouge : échec
* Bleu : en cours



---

### 5. Consultation des logs

![img_3.png](screens/img_3.png)

---

## Résultats obtenus

Fichiers générés :

```
data/raw/sales.csv
data/processed/sales_clean.csv
data/curated/sales_curated.csv
```
![img_4.png](screens/img_4.png)


---

## Conclusion

Cet atelier montre comment :

* Construire un pipeline Big Data simple
* Orchestrer les étapes avec Apache Airflow
* Superviser l’exécution via une interface graphique
* Vérifier les résultats du Data Lake et du Data Lakehouse

Base idéale avant des pipelines Big Data plus avancés (Spark, Hadoop, BI).
