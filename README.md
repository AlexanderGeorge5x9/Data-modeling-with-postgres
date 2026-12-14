# 🐘 Sparkify Star Schema Data Modeling with PostgreSQL

> End-to-end relational star schema and Python ETL pipeline ingesting JSON song & user activity logs.

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Star_Schema-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Python](https://img.shields.io/badge/Python-psycopg2_ETL-3776AB?style=flat-square&logo=python&logoColor=white)

![🐘 Sparkify Star Schema Data Modeling with PostgreSQL](assets/hero_visual.png)

## 📌 Overview
Builds a PostgreSQL relational warehouse optimized for analytical queries on Sparkify's streaming logs. Automates table creation, JSON directory traversal, timestamp decomposition, and artist/song foreign-key matching.

## 📊 Key Metrics & Findings
| Metric | Value |
| :--- | :--- |
| **Song-Play Events Ingested** | 6,820 `NextSong` events |
| **Schema Design** | 1 Fact Table (`songplays`) + 4 Dimension Tables (`users`, `songs`, `artists`, `time`) |
| **Conflict Handling** | `ON CONFLICT DO NOTHING` / `DO UPDATE` upserts for idempotent loads |
| **Scripts** | `create_tables.py`, `sql_queries.py`, `etl.py`, `test.ipynb` |

## 🏗️ Workflow Architecture
```mermaid
erDiagram
    songplays ||--o{ users : user_id
    songplays ||--o{ songs : song_id
    songplays ||--o{ artists : artist_id
    songplays ||--o{ time : start_time
    songplays {
        serial songplay_id PK
        timestamp start_time
        varchar user_id
        varchar level
        varchar song_id
        varchar artist_id
        int session_id
    }
    users {
        varchar user_id PK
        varchar first_name
        varchar last_name
        varchar gender
        varchar level
    }
    songs {
        varchar song_id PK
        varchar title
        varchar artist_id
        int year
        numeric duration
    }
    artists {
        varchar artist_id PK
        varchar name
        varchar location
    }
    time {
        timestamp start_time PK
        int hour
        int day
        int week
        int month
        int year
    }
```

## 🔧 Code Quality & Fixes Applied
- Removed `.ipynb_checkpoints/` and `__pycache__/*.pyc` clutter and added `.gitignore`.

## 📂 Repository Structure
```text
Data-modeling-with-postgres/
├── assets/hero_visual.png
├── data/ (log_data & song_data JSONs)
├── create_tables.py
├── sql_queries.py
├── etl.py
├── etl.ipynb & test.ipynb
└── README.md
```

## 🚀 Quick Start
```bash
pip install psycopg2-binary pandas
python create_tables.py
python etl.py
```
