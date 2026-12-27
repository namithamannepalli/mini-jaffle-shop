# Mini Jaffle Shop

A small data pipeline for retail orders. It loads raw CSV files into PostgreSQL, cleans them, and builds tables that are ready for analysis, using [dbt](https://docs.getdbt.com).

Based on dbt Labs' [jaffle-shop](https://github.com/dbt-labs/jaffle-shop) example project.

## Workflow

| Step | Folder | What happens |
| --- | --- | --- |
| 1. Load | `seeds/jaffle-data/` | Six raw CSV files (customers, orders, items, products, stores, supplies) load into the `raw` schema. |
| 2. Clean | `models/staging/` | One view per raw table. Columns are renamed, cents become dollars, and timestamps become dates. |
| 3. Model | `models/marts/` | Analysis tables: `customers`, `orders`, `order_items`, `products`, `locations`, `supplies`. |
| 4. Test | the `.yml` file next to each model | Uniqueness, missing values, links between tables, totals that must add up, and unit tests. |

Other folders:

- `macros/`: SQL helpers used by the models.
- `docs/images/`: setup screenshots.
- `ci/dbt_cloud/`: dbt Cloud pipeline files, **not active**. See below.

## Run it

You need Python, PostgreSQL, and an empty database named `mini_jaffle_shop`.

```sh
pip install -r requirements.txt
cp .env.example .env            # then put your password in .env
set -a; source .env; set +a

dbt deps
dbt seed --full-refresh --vars '{"load_source_data": true}'
dbt build --exclude resource_type:seed
```

The connection is defined in `profiles.yml`, which reads the variables from `.env`. The results are in the `analytics` schema.

To generate fresh data instead of using the CSV files here, see the `gen` task in `Taskfile.yml`. It replaces `seeds/jaffle-data/`.

## dbt Cloud pipelines

The files in `ci/dbt_cloud/` came with the original project and point at dbt Labs' own dbt Cloud account. To use them, change the account, project and job IDs to yours, add a `DBT_CLOUD_API_KEY` secret to the repository, and move the three `.yml` files to `.github/workflows/`.
