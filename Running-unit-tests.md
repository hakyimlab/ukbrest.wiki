# Run PostgreSQL using Docker
Once in the root directory of ukbREST, first of all, run your Docker and then this command:

```bash
$ bash utils/scripts/run_postgresql.sh
```

That command will pull the PostgreSQL docker image and run the server locally.

# Install bgenix (optional)
You need to install [bgenix](https://bitbucket.org/gavinband/bgen) if you want to run the tests for genotype query. The `bgenix` command needs to be visible in the path.

`bgenix` is already installed within the Docker image of ukbREST.

# Run unit tests
You need to have a Conda environment (assumed to be named `ukbrest` here).

```bash
$ conda activate ukbrest
$ python -m unittest discover .
[...]
----------------------------------------------------------------------
Ran 145 tests in 83.173s

OK (skipped=10)
```