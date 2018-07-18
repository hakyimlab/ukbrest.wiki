# Run PostgreSQL using Docker
Once you start Docker, run the PostgreSQL container using this script in the repository:

```
$ bash utils/scripts/run_postgresql.sh
```

When you stop it (Ctrl-C) all data will be wiped out. This is fine since this is just a test.


# Adjust PYTHONPATH
Open a different terminal, and make sure you are in in the folder where you downloaded and unpacked ukbREST, and run:

```
$ export PYTHONPATH=.
```


# Load sample CSV data into PostgreSQL
In the same terminal run:
```
$ conda activate ukbrest
$ python ukbrest/load_data.py \
  --pheno-dir tests/data/pheno2sql/example14/ \
  --db-uri postgresql://test:test@localhost:5432/ukb \
  --bgen-sample-file tests/data/pheno2sql/example14/impv2.sample
[...]
2018-07-18 10:28:43,772 - ukbrest - INFO - Loading finished!
```


# Start ukbREST server

```
$ gunicorn ukbrest.wsgi:app
```

or

```
$ python 
```


# Query examples
## From command line
## From YAML query file