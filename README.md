# Localdatawarehouse
medallion-architecture pipeline — bronze → silver → gold   for a local datawarehouse

Note: This remains a lab practice prepared for NUS Executive Education by sowjs for internal educational purposes only. Please do not distribute it.


# End-to-End Local Data Warehouse — Lab

A beginner lab in three parts, every command **executed and verified ** (Python 3.12, polars 2.2.0, deltalake 1.7.0, dlt 1.33.0,
duckdb 2.0.1):

| Part | What you build | Tools |
|---|---|---|
| 1. Bronze → Silver → Gold | Medallion pipeline on Delta Lake with an SCD Type 2 customer dimension and star-schema gold KPIs — run exactly as shipped | Jupyter + Polars + `deltalake` |
| 2. DuckDB as the warehouse | A single-file DuckDB warehouse that reads the gold Delta tables natively and serves SQL KPI queries | `duckdb` |
| 3. Loading from an API with dlt | A pipeline that pulls live GitHub issues from the GitHub REST API into a DuckDB file, following the official [dlt tutorial](https://dlthub.com/docs/tutorial/load-data-from-an-api) | `dlt` |

---

## Files

- `L02_data_warehouse_setup_and_verify.ipynb` — the student guide. Open it in Jupyter, run
  top-to-bottom, and it *is* the lab: setup, the three pipeline runs, the
  DuckDB warehouse, and the dlt pipeline, with verified expected outputs
  in each section.

## Quick start (what the notebook does)
Student Instructions
1. Download the lab files
Open the setup notebook and run its first cell to download the lab repository to your computer. Run the setup cell only once. If the localdatawarehouse folder already exists, use that copy instead of cloning it again.

# 2. inside the notebook (all cells):
#    - execute its 01/02/03 notebooks (bronze → silver → gold)
#    - build warehouse.duckdb from the gold Delta tables (delta extension)
#    - run dlt quick_start 


# Instructions: Run tthe pipeline notebooks in order
Open the downloaded localdatawarehouse folder in Jupyter. Run each pipeline notebook from top to bottom, in this order:
1. Bronze — loads the raw data.
2. Silver — cleans and transforms the Bronze data.
3. Gold — creates the final tables for analysis.
Complete each notebook before moving to the next one. This order matters because each stage uses the data created by the previous stage.
3. Check the generated data
After the Gold notebook finishes, the Bronze, Silver, and Gold data should be available on your laptop in the locations created by the notebooks. You can then continue with the remaining lab activities, such as querying the Gold data with DuckDB.
Before you start: Make sure you have the required Python version and packages installed, as described in the setup notebook. Ensure that all notebook cells finish successfully before moving o

