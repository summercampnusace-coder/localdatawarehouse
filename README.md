# localdatawarehouse
medallion-architecture pipeline — bronze → silver → gold   for a local datawarehouse

Note: This remains a lab practice prepared for NUS Executive Education by sowjs for internal educational purposes only. Please do not distribute it.


# End-to-End Local Data Warehouse — Lab

A beginner lab in three parts, every command **executed and verified ** (Python 3.12, polars 2.2.0, deltalake 1.7.0, dlt 1.33.0,
duckdb 2.0.1):

| Part | What you build | Tools |
|---|---|---|
| 1. Bronze → Silver → Gold | Medallion pipeline on Delta Lake with an SCD Type 2 customer dimension and star-schema gold KPIs — the [fabric-analytics-pipeline](https://github.com/ChetanSarda99/fabric-analytics-pipeline) reference repo, run exactly as shipped | Jupyter + Polars + `deltalake` |
| 2. DuckDB as the warehouse | A single-file DuckDB warehouse that reads the gold Delta tables natively and serves SQL KPI queries | `duckdb` |
| 3. Loading from an API with dlt | A pipeline that pulls live GitHub issues from the GitHub REST API into a DuckDB file, following the official [dlt tutorial](https://dlthub.com/docs/tutorial/load-data-from-an-api) | `dlt` |

---

## Files

- `00_lab_guide.ipynb` — the student guide. Open it in Jupyter, run
  top-to-bottom, and it *is* the lab: setup, the three pipeline runs, the
  DuckDB warehouse, and the dlt pipeline, with verified expected outputs
  in each section.

## Quick start (what the notebook does)

```bash
# 1. venv + deps
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install polars deltalake pandas pyarrow jupyter matplotlib dlt duckdb ipykernel
python -m ipykernel install --user --name labenv --display-name "Lab (venv)"
jupyter lab

# 2. inside the notebook (all cells):
#    - clone datawarehouse-pipeline
#    - execute its 01/02/03 notebooks (bronze → silver → gold)
#    - build warehouse.duckdb from the gold Delta tables (delta extension)
#    - run dlt quick_start 
