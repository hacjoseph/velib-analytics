# Vélib' Analytics

Projet de data engineering de bout en bout sur les données des vélos en libre-service parisiens.

**Question métier :** quelles stations Vélib' sont vides ou pleines, à quelles heures, dans quels
quartiers, et quel est l'impact de la météo sur la disponibilité ?

> 🚧 Projet en cours — la semaine 1 (ingestion et stockage brut) est terminée.
> Voir la [feuille de route](#feuille-de-route).

## Architecture

```mermaid
flowchart LR
    subgraph sources["Sources (API publiques)"]
        gbfs["Vélib' GBFS<br/>station_status<br/>station_information"]
        meteo["Open-Meteo<br/>météo horaire"]
    end

    subgraph orchestration["Apache Airflow 3"]
        dag_ing["DAG velib_ingestion<br/>toutes les 15 min"]
        dag_tr["DAG velib_transformation<br/>toutes les heures"]
    end

    subgraph lake["Stockage objet (RustFS, compatible S3)"]
        raw["velib-raw<br/>JSON gzip partitionné par date"]
    end

    subgraph warehouse["Warehouse DuckDB"]
        rawdb["schéma raw"]
        dbt["dbt<br/>staging → intermediate → marts<br/>modèle en étoile + SCD2"]
    end

    subgraph serving["Serving (PostgreSQL)"]
        pg["schéma analytics<br/>rôle en lecture seule"]
    end

    bi["Metabase<br/>dashboards"]

    gbfs --> raw
    meteo --> raw
    raw --> rawdb
    rawdb --> dbt
    dbt --> pg
    pg --> bi

    dag_ing -. "ingest + load" .-> raw
    dag_tr -. "freshness, build, publish" .-> dbt
```

## Sources de données

| Source | API | Contenu | Format |
|---|---|---|---|
| `station_status` | Vélib' GBFS | Vélos disponibles (mécaniques / électriques) et places libres, en temps réel | Un objet par station |
| `station_information` | Vélib' GBFS | Référentiel des stations : nom, coordonnées, capacité | Un objet par station |
| `weather_hourly` | Open-Meteo | Météo horaire à Paris : température, précipitations, vent, code météo | Une liste par variable |

Les deux API sont gratuites et ne demandent pas de clé.

## Organisation des données brutes

```
s3://velib-raw/raw/<domain>/<source>/dt=YYYY-MM-DD/<source>_YYYYMMDDTHHMMSSZ.json.gz
```

Exemple : `raw/velib/station_status/dt=2026-11-24/station_status_20261124T154500Z.json.gz`

## Outils

| Couche | Outil | Pourquoi |
|---|---|---|
| Ingestion | Python, `requests`, `boto3` | Simple, typé et testable |
| Packaging | Docker, Docker Compose | Le même environnement partout |
| Stockage brut | RustFS (compatible S3) | Remplace AWS S3 en local|
| Exploration | DuckDB | Interroge directement le JSON compressé sur S3 |

## Démarrage

Prérequis : Docker avec Compose v2, et Python 3.11 ou plus (seulement pour le développement local).

```bash
cp .env.example .env              # puis mettre un secret solide : openssl rand -hex 24
docker compose up -d --build      # stockage objet + ingestion toutes les 10 minutes
docker compose logs -f ingestion-scheduler
```

- Console du stockage : http://localhost:9001 (identifiants du fichier `.env`)
- Lancer une seule source, une fois : `docker compose run --rm ingestion station_status`

### Développement local (sans Docker)

```bash
python3 -m venv env && source env/bin/activate
pip install -r requirements.txt
python -m ingestion.main                    # écrit dans ./data/raw (STORAGE_BACKEND=local)
```

## Structure du projet

```
velib-analytics/
├── ingestion/                  # collecte des API → stockage brut S3
│   ├── main.py                 # point d'entrée : lance chaque source, renvoie le code de sortie
│   ├── sources.py              # catalogue des API et de leurs règles de validation
│   ├── storage.py              # interface Storage : disque local ou S3
│   └── common.py               # session HTTP avec retries, logs, noms des objets
├── loading/                    # chargement incrémental et idempotent dans DuckDB (schéma raw)
│   └── main.py
├── transform/                  # projet dbt velib_analytics
│   ├── dbt_project.yml
│   ├── profiles.yml            # versionné : chemin et limites lus dans les variables d'environnement
│   ├── packages.yml            # dbt_utils
│   ├── requirements.txt
│   ├── models/
│   │   ├── staging/            # une source = un modèle : nettoyer, typer, renommer
│   │   ├── intermediate/       # logique métier réutilisable (dédoublonnage, fill_rate, état)
│   │   └── marts/              # modèle en étoile : fct_station_availability + 3 dimensions
│   ├── snapshots/              # snap_velib__stations (SCD2)
│   ├── seeds/                  # wmo_weather_codes.csv
│   ├── macros/                 # snapshot_at depuis le nom de fichier, règle « station atypique »
│   └── tests/                  # tests singuliers (versions SCD2 sans chevauchement)
├── serving/                    # publication des marts dans Postgres (Write-Audit-Publish)
│   ├── main.py
│   └── postgres-init/
│       └── 01-init.sh          # base analytics, rôles writer / reader / metabase
├── orchestration/              # Apache Airflow 3
│   ├── Dockerfile              # image Airflow + venv isolé du pipeline
│   └── dags/
│       ├── .airflowignore
│       ├── velib_ingestion.py        # (?) toutes les 15 min
│       ├── velib_transformation.py   # (?) toutes les heures
│       └── common/
│           └── pipeline.py     # lance python -m … et traduit les codes de sortie
├── docs/
│   └── images/                 # captures du dashboard Metabase
├── explore_api.py              # explorations de la semaine 1
├── explore_weather.py
├── explore_duckdb.py
├── Dockerfile                  # image d'ingestion et de chargement
├── docker-compose.yml          # 7 services, profils jobs / orchestration / bi
├── requirements.txt
├── .env.example                # toutes les variables, sans valeur réelle
└── README.md
```

## Transformation (dbt)

Les données brutes chargées dans DuckDB sont transformées avec **dbt** (`transform/`), en trois couches et un modèle en étoile.

### Lignage

```mermaid
flowchart LR
    subgraph raw[raw - DuckDB]
        r1[station_status]
        r2[station_information]
        r3[weather_hourly]
    end
    subgraph staging
        s1[stg_velib__station_status]
        s2[stg_velib__station_information]
        s3[stg_open_meteo__weather_hourly]
    end
    subgraph intermediate
        i1[int_velib__station_status_enriched]
        i2[int_velib__stations_current]
        i3[int_weather_hourly_deduplicated]
    end
    subgraph marts
        f[fct_station_availability]
        d1[dim_station]
        d2[dim_time]
        d3[dim_weather]
    end
    snap[(snap_velib__stations<br/>snapshot SCD2)]
    seed[/seed wmo_weather_codes/]

    r1 --> s1 --> i1
    r2 --> s2 --> i2
    r3 --> s3 --> i3
    i2 --> i1
    i2 --> snap --> d1
    i3 --> d3
    seed --> d3
    i1 --> f
    d1 --> f
    d3 --> f
```

| Couche | Rôle | Matérialisation |
|---|---|---|
| `staging` | Une vue par source : extraction du JSON, typage, renommage. Tout l'historique est conservé. | vue |
| `intermediate` | Logique métier : dédoublonnage de la météo, référentiel courant des stations, états et taux de remplissage. | vue |
| `marts` | Modèle en étoile pour l'analyse et le dashboard. | table |
| `snapshots` | Historique des stations (SCD de type 2). | table (à état) |

### Modèle en étoile

```mermaid
erDiagram
    dim_station ||--o{ fct_station_availability : station_key
    dim_time ||--o{ fct_station_availability : hour_utc
    dim_weather |o--o{ fct_station_availability : weather_at

    fct_station_availability {
        varchar station_key FK
        timestamp hour_utc FK
        timestamp weather_at FK
        bigint station_id
        timestamp snapshot_at
        int num_bikes_available
        int num_docks_available
        int num_unavailable_docks
        double fill_rate
        varchar station_state
    }
    dim_station {
        varchar station_key PK
        bigint station_id
        varchar station_name
        int capacity
        boolean is_atypical
        timestamp valid_from
        timestamp valid_to
        boolean is_current
    }
    dim_time {
        timestamp hour_utc PK
        date local_date
        int local_hour
        varchar day_name_fr
        boolean is_weekend
        varchar time_slot
    }
    dim_weather {
        timestamp weather_at PK
        double temperature_c
        double precipitation_mm
        varchar weather_label_fr
        varchar weather_category
        varchar precipitation_band
    }
```

### Qualité des données

`<N>` tests au total, lancés par `dbt build` :

- **Unicité et non-nullité** des clés, y compris le grain du fait (`station_id` + `snapshot_at`).
- **Intégrité référentielle** entre le fait et les trois dimensions, et vers le seed WMO.
- **Règles métier** : bornes de valeurs, valeurs autorisées, cohérence vélos mécaniques + électriques = total.
- **SCD2** : une seule version courante par station, et aucun chevauchement de périodes (test singulier).
- **Continuité** des heures météo et de la dimension temps.
- **Fraîcheur des sources** (`dbt source freshness`) : alerte après 1 h, erreur après 3 h.

### Lancer la transformation

```bash
cd transform
pip install -r requirements.txt
dbt deps                 # installs dbt_utils
dbt seed                 # loads WMO weather codes
dbt snapshot             # records station changes (SCD2)
dbt build                # models + tests
dbt docs generate && dbt docs serve --host 127.0.0.1 --port 8080
```

## Orchestration (Airflow)

Le pipeline est orchestré par **Apache Airflow 3.3** (LocalExecutor), dans Docker Compose (profil `orchestration`).

| DAG | Planification | Tâches |
|---|---|---|
| `velib_ingestion` | `*/15 * * * *` | pour chaque source : `ingest_<source> >> load_<source>` |
| `velib_transformation` | `7 * * * *` | `dbt_source_freshness >> dbt_build >> publish_marts` |

## Couche de serving (PostgreSQL)

Metabase ne lit pas directement DuckDB, pour deux raisons :
1. DuckDB verrouille le fichier pendant qu'Airflow écrit dedans ;
2. l'image officielle de Metabase n'embarque pas de driver DuckDB.

Après un `dbt build` réussi, la tâche `publish_marts` (package `serving`) recopie les tables de `marts` dans le schéma `analytics` d'une base PostgreSQL dédiée, **en une seule transaction**.

Rôles PostgreSQL (principe du moindre privilège) :
- `analytics_writer` : propriétaire du schéma `analytics`, utilisé par `publish_marts` ;
- `metabase_reader` : lecture seule sur `analytics`, utilisé par Metabase pour lire les données ;
- `metabase` : propriétaire de la base applicative de Metabase.

## Visualisation (Metabase)

Le dashboard « Vélib' — Disponibilité des stations » a deux onglets :

**Temps réel** : stations en service, part des stations vides et pleines, vélos disponibles, part de vélos électriques, cartes des stations vides et pleines.

![Dashboard temps réel](docs/images/dashboard_realtime.png)

**Analyse** : profil horaire semaine / week-end, tableau croisé heure × jour, stations le plus souvent vides, effet de la pluie.

![Dashboard analyse](docs/images/dashboard_analysis.png)

## Lancer le projet

```bash
cp .env.example .env        # puis renseigner les mots de passe et les clés
docker compose --profile orchestration --profile bi up -d --build
```

| Service | URL |
|---|---|
| Airflow | http://localhost:8081 |
| Metabase | http://localhost:3000 |
| Documentation dbt | http://localhost:8080 (`dbt docs serve --port 8080`) |

Tous les ports sont liés à `127.0.0.1` : les services ne sont pas exposés sur le réseau. L'ensemble consomme environ 2,5 Go de RAM.


## Feuille de route

- [x] **Semaine 1** — Ingestion, stockage brut, Docker, exploration avec DuckDB
- [x] **Semaine 2** — Modèles dbt (staging / intermediate / marts), schéma en étoile, tests, documentation
- [x] **Semaine 3** — DAGs Airflow (à la place de l'ordonnanceur provisoire), dashboard Metabase
- [ ] **Semaine 4** — CI avec GitHub Actions, migration cloud, Terraform