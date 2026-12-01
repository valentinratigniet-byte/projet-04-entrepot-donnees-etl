# Projet 04 — Entrepôt de données & pipeline ETL multi-sources

[![CI](https://github.com/valentinratigniet-byte/projet-04-entrepot-donnees-etl/actions/workflows/ci.yml/badge.svg)](https://github.com/valentinratigniet-byte/projet-04-entrepot-donnees-etl/actions/workflows/ci.yml)

> Les données utiles vivent dans des systèmes séparés. Un Data Engineer les
> **centralise dans un entrepôt** modélisé pour que les analystes travaillent vite
> et juste. Ce projet ingère **3 sources hétérogènes**, les transforme en schéma en
> étoile, et les charge dans un **data warehouse interrogeable** — le tout
> orchestré et **rejouable en une commande**.

🗺️ **[Schéma du dépôt (GitDiagram)](https://gitdiagram.com/valentinratigniet-byte/projet-04-entrepot-donnees-etl)** : vue d'ensemble générée automatiquement à partir du code.

## 🧩 3 sources → 1 entrepôt (DuckDB)

```mermaid
flowchart LR
    PG[("PostgreSQL<br/>Projet 07")] -->|ATTACH postgres| RAW
    CAL["Calendrier<br/>généré"] --> RAW
    METEO["API Open-Meteo<br/>sans clé"] --> RAW
    RAW[("raw")] -->|dbt| STG["staging<br/>6 vues"]
    STG -->|dbt| MARTS["marts<br/>étoile fct_sales + dim_*"]
    MARTS --> Q["Requêtes analytiques<br/>ventes × météo"]

    style MARTS fill:#137A8B,color:#fff
    style PG fill:#E4A93C,color:#1a1a1a
```

| Source | Type | Extraction |
|---|---|---|
| Ventes (base du [Projet 07](https://github.com/valentinratigniet-byte/projet-07-base-ecommerce)) | Base PostgreSQL | DuckDB attache Postgres (`ATTACH … TYPE postgres`) |
| Calendrier | Générée | `generate_series` de dates |
| Météo quotidienne | API REST | Open-Meteo (archive), sans clé |

Architecture détaillée + schéma dimensionnel : **[docs/architecture.md](docs/architecture.md)**.

## 🧭 Méthodologie : la démarche, étape par étape

**1. Partir d'une question qui oblige à croiser des sources.** « Vend-on différemment quand il pleut ? » : ni la
base de ventes ni l'API météo ne peut y répondre seule. Le besoin justifie l'entrepôt.

**2. Choisir l'extraction selon la source.** La base PostgreSQL est attachée en lecture seule par DuckDB
(`ATTACH … READ_ONLY`), sans export intermédiaire. La météo vient de l'archive Open-Meteo, sans clé, plafonnée à
la date du jour moins quelques jours (l'archive ne couvre pas le futur). Le calendrier est généré, pour ne pas
dépendre des jours où il y a eu des ventes.

**3. Copier d'abord, transformer ensuite.** Tout atterrit tel quel dans `raw`, puis dbt construit `staging`
(nettoyage, 6 vues) et `marts` (l'étoile). Recharger `raw` ne change aucune règle ; changer une règle ne demande
pas de réinterroger les sources.

**4. Mettre la météo dans la dimension date.** La météo est un attribut du jour : en la fusionnant dans
`dim_date` (avec un indicateur « jour pluvieux » et des tranches de température), le croisement ventes × météo
devient une simple jointure, sans table de faits supplémentaire.

**5. Tester, orchestrer, rejouer.** 11 tests dbt (clés uniques, non nulles, jointures fait → dimensions), un flux
Prefect `extract → dbt run → dbt test` avec relances, et une seule commande pour tout reconstruire.

**Ce que j'ai écarté et pourquoi :** un serveur d'entrepôt (DuckDB, un simple fichier, suffit à ce volume), une
table de faits météo séparée (la météo n'a qu'une valeur par jour). **Limite :** les ventes sont fictives (Faker,
Projet 07), donc le croisement ventes × météo montre la méthode, pas un vrai effet ; la météo est celle de Paris
pour toutes les ventes.

## ✨ Ce que le projet démontre

- **Intégration multi-sources** : DB + API + généré, réunies dans un entrepôt.
- **Modélisation dimensionnelle** : étoile `fct_sales` + `dim_date` / `dim_product` /
  `dim_customer`. `dim_date` **fusionne calendrier + météo** → on croise
  **ventes × météo** en une requête.
- **ETL medallion** : `raw` → `staging` → `marts` (dbt-duckdb), **11 tests** verts.
- **Orchestration** (Prefect) : `extract → dbt run → dbt test`, retries, logs, échec propre.
- **Pipeline rejouable en une commande.**

## ✅ Validé (exécuté)

```
Flow 'entrepot-etl' :
  ✅ extract  → 3 sources dans raw (ventes 121 331 lignes, météo 735 j)
  ✅ dbt run  → 10 modèles (6 staging + 4 marts)
  ✅ dbt test → 11 tests PASS
```
Requêtes analytiques de validation dans [`analytics/queries.sql`](analytics/queries.sql)
(CA mensuel, ventes × météo, ventes par température, top catégories).

## 🚀 Reproduire — une commande

Prérequis : base du Projet 07 lancée (Docker, port 5433) + Python.

```bash
pip install -r requirements.txt
python etl/flow.py          # extract (Postgres + calendrier + API météo) → dbt run → dbt test
```

Interroger l'entrepôt :
```bash
duckdb warehouse/warehouse.duckdb < analytics/queries.sql
```

Étape par étape :
```bash
python etl/extract.py                              # → warehouse.duckdb (schéma raw)
cd warehouse && export DBT_PROFILES_DIR=$PWD       # (Windows : set DBT_PROFILES_DIR=%CD%)
python -m dbt.cli.main run && python -m dbt.cli.main test
```

## 🗂️ Structure

```
projet-04-entrepot-donnees-etl/
├── etl/
│   ├── extract.py        ← extraction 3 sources → DuckDB (raw)
│   └── flow.py           ← orchestration Prefect (extract → dbt run → dbt test)
├── warehouse/            ← projet dbt-duckdb (entrepôt = warehouse.duckdb)
│   └── models/ staging/ + marts/ (étoile)
├── analytics/queries.sql ← requêtes de validation
└── docs/architecture.md  ← diagramme + schéma dimensionnel
```

---

*Projet 04 du [Portfolio Data](https://github.com/valentinratigniet-byte). Cœur du profil Data Engineer : centraliser des
sources hétérogènes dans un entrepôt modélisé, orchestré et rejouable.*
