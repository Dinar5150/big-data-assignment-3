# Big Data Assignment 3

This repository contains the notebook for Assignment 3: Apache Spark SQL and MLlib.

## Files

- `assignment3_spark_sql_mllib.ipynb` - final notebook to run in Colab or locally.
- `build_notebook.py` - small script that creates the notebook.
- `requirements.txt` - Python packages needed for local testing.

## How to Run

1. Put `products.jsonl` and `reviews.jsonl` in the `data` folder.
2. Open `assignment3_spark_sql_mllib.ipynb`.
3. Change `SID = 123456` to the real student ID.
4. Run all cells from top to bottom.

The notebook also has an optional download cell. Set `DOWNLOAD_DATA = True` only if the files are not already downloaded.

For local Windows testing, Spark needs a supported Java version. The notebook automatically uses conda OpenJDK 17 if it is installed in the active environment.
