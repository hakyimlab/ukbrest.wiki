Table of Contents
=================

   * [Run PostgreSQL locally using Docker](#run-postgresql-locally-using-docker)
   * [Install bgenix (optional)](#install-bgenix-optional)
   * [Run unit tests](#run-unit-tests)

Refer to the [installation instructions](https://github.com/hakyimlab/ukbrest/wiki/Installation-instructions) before trying to run the unit tests.

# Run PostgreSQL locally using Docker
Once in the root directory of ukbREST, first of all, run your Docker and then this command:

```
$ sudo bash utils/scripts/run_postgresql.sh
```

That command will pull the PostgreSQL docker image and run the PostgreSQL server locally. You need to open a new terminal for then next steps.

# Optional dependencies
You need to install [bgenix](https://bitbucket.org/gavinband/bgen) and [qctool](https://bitbucket.org/gavinband/qctool) if you want to run the tests for genotype query. The `bgenix` and `qctool` commands need to be visible in the path.

# Run unit tests
You need to have a Conda environment (assumed to be named `ukbrest` here).

```
$ conda activate ukbrest
$ python -m unittest discover .
[...]
----------------------------------------------------------------------
Ran 145 tests in 83.173s

OK (skipped=10)
```