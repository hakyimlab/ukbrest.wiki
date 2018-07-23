Table of Contents
=================

   * [Table of Contents](#table-of-contents)
   * [Run PostgreSQL using Docker](#run-postgresql-using-docker)
   * [Load sample CSV data into PostgreSQL](#load-sample-csv-data-into-postgresql)
      * [Using Python scripts](#using-python-scripts)
      * [Using the ukbREST Docker image](#using-the-ukbrest-docker-image)
      * [PostgreSQL data schema](#postgresql-data-schema)
   * [Load additional files](#load-additional-files)
   * [Start ukbREST server](#start-ukbrest-server)
      * [Using the ukbREST Docker image](#using-the-ukbrest-docker-image-1)
      * [Using Flask](#using-flask)
      * [Using Gunicorn (for production)](#using-gunicorn-for-production)
         * [HTTP Basic authentication](#http-basic-authentication)
         * [SSL support](#ssl-support)
   * [Query examples](#query-examples)
      * [From command line](#from-command-line)
      * [From YAML query file](#from-yaml-query-file)

These instructions are intended to walk you though the loading of sample data into the database and make some queries. Here we show how to do it using both approaches: either if you installed the ukbREST Docker image or if you are running the ukbREST code natively.

You need to clone/download this repository.

# Run PostgreSQL using Docker
If you followed the installation instructions, you already have Docker, the PostgreSQL docker image, and the ukbREST code or docker image as well.

If you didn't run PostgreSQL, you can run a test instance using Docker with this command (from the root of the repository folder):

```
$ bash utils/scripts/run_postgresql.sh
```

When you stop it (Ctrl-C) all data will be wiped out. This is fine since this is just a test.


# Load sample CSV data into PostgreSQL
Here we use sample data in `tests/data/pheno2sql/example14/` to load it into our PostgreSQL database.

## Using Python scripts
First of all, we'll load the data using the Python scripts directly. Inside a terminal you should move to the repository folder and run:
```
$ export PYTHONPATH=.
$ conda activate ukbrest
$ python ukbrest/load_data.py \
  --pheno-dir tests/data/pheno2sql/example14/ \
  --db-uri postgresql://test:test@localhost:5432/ukb \
  --bgen-sample-file tests/data/pheno2sql/example14/impv2.sample
[...]
2018-07-18 10:28:43,772 - ukbrest - INFO - Loading finished!
```

Now the sample data in `tests/data/pheno2sql/example14/` (`.csv` and `.html` files) was loaded into the PostgreSQL database. We explain the schema of this database [below](#postgresql-data-schema).

## Using the ukbREST Docker image
You can also do exactly the same but using the [ukbREST Docker image](https://hub.docker.com/r/hakyimlab/ukbrest/). The command in this case is (you need to change the paths):

<pre>
$ docker run --rm --net ukb \
  -v <b>/Users/miltondp/projects/ukbrest/tests/data/pheno2sql/example14/</b>:/var/lib/genotype \
  -v <b>/Users/miltondp/projects/ukbrest/tests/data/pheno2sql/example14/</b>:/var/lib/phenotype \
  -e UKBREST_GENOTYPE_BGEN_SAMPLE_FILE="impv2.sample" \
  -e UKBREST_DB_URI="postgresql://test:test@pg:5432/ukb" \
  hakyimlab/ukbrest --load
[...]
2018-07-20 22:50:34,962 - ukbrest - INFO - Loading finished!
</pre>

This creates a container, runs the data loading code into PostgreSQL, and quits.

Note that here we need to specify the full path of our directory. Using the Docker image seems more complicated, but you don't have to install any dependencies. Here is a brief explanation of the parameters:

* `--rm`: it means that the container will be removed after finishing.
* `--net ukb`: specifies the network name you created in the installation instructions. Both PostgreSQL and ukbREST must run inside the same network.
* `-v /my/local/path/with/genotypes:/var/lib/genotype`: with `-v` you mount a local path inside the container. Here you are saying that your local path `/my/local/path/with/genotypes` has the BGEN files and their sample file.
* `-v /my/local/path/with/phenotypes:/var/lib/phenotype`: here you specify your local path where the data resides (.csv and .html files). Although here we have simulate data (and the phenotypes and genotypes directory is the same), you generate these files using the `ukbconv` utility provided by the UK Biobank.
* `-e UKBREST_GENOTYPE_BGEN_SAMPLE_FILE="impv2.sample"`: the `-e` parameter in Docker means that you want to specify an environmental variable. ukbREST supports many of these variables that let you change the behavior. In this case, `UKBREST_GENOTYPE_BGEN_SAMPLE_FILE` specifies the name of the BGEN sample file, which is relative to `/var/lib/genotype`.
* `-e UKBREST_DB_URI="postgresql://test:test@pg:5432/ukb"`: here we specified another environmental variable, `UKBREST_DB_URI`, which is the connection string to PostgreSQL. `test`/`test` is our user/password, `pg` is the name of the container and `ukb` the database name (you specified both of these when running the container.
* `--load`: indicates to load the main data (csv and html).

You can specify/change many environmental variables with `-e`. You can take a look at the full list in [this page](https://github.com/hakyimlab/ukbrest/wiki/Environmental-variables-for-the-ukbREST-Docker-image).


## PostgreSQL data schema
That's it, your data is now loaded into PostgreSQL. Below you have some more technical details about this, but it is not necessary to read it (although very useful), and you can go to the next section in this page.

The previous steps created the necessary tables in your PostgreSQL instance. If you take a look at the folder `tests/data/pheno2sql/example14/`, you'll find two CSV files with their corresponding HTML metadata files (it has the data types, etc); this simulated data mimics the files you got from UK Biobank. The data itself is loaded in tables `ukb_pheno_0_00` and `ukb_pheno_1_00` (there could be many more according to the number of data fields of your application). You'll also find a `impv2.sample` file, this is the sample file of your BGENs and the order of the sample IDs was loaded into table `bgen_samples`. In table `fields` you'll find all the metadata present in the HTML files: all data fields information is stored here: description of the field, where it is stored (table), field ID, data type, coding, instances and arrays.


# Load additional files
ukbREST allows you to load any extra data about samples. For example, you can load the Sample-QC or relatedness files, which in previous releases they were delivered separately (not in CSV files). We'll cover this [later](https://github.com/hakyimlab/ukbrest/wiki/Load-real-UK-Biobank-data).


# Start ukbREST server
Now all your data is inside the PostgreSQL database. You just need to start the server. You can do this in several ways, and depending on your use case, you can pick the most appropriate for you. The easiest, as already mentioned, is to use the ukbREST Docker image. If you choose to run the server natively, you can run Flask for testing purposes or Gunicorn for production.

## Using the ukbREST Docker image 
TODO: update this output with new docker image

<pre>
$ docker run --rm --net ukb -p 5000:5000 \
  -e UKBREST_DB_URI="postgresql://test:test@pg:5432/ukb" \
  hakyimlab/ukbrest
2018-07-23 16:15:13,902 - ukbrest - WARNING - The genotype directory does not exist. You have to mount it using the option "-v hostDir:/var/lib/genotype" of "docker run"
[2018-07-23 16:15:14 +0000] [1] [INFO] Starting gunicorn 19.7.1
[2018-07-23 16:15:14 +0000] [1] [INFO] Listening at: http://0.0.0.0:5000 (1)
[2018-07-23 16:15:14 +0000] [1] [INFO] Using worker: eventlet
[2018-07-23 16:15:14 +0000] [10] [INFO] Booting worker with pid: 10
[2018-07-23 16:15:14 +0000] [11] [INFO] Booting worker with pid: 11
[2018-07-23 16:15:14 +0000] [12] [INFO] Booting worker with pid: 12
[2018-07-23 16:15:14 +0000] [13] [INFO] Booting worker with pid: 13
[...]
</pre>

This will run ukbREST using our Docker image. Behind the scenes it runs Gunicorn. You should take a look at the [Dockerfile](https://github.com/hakyimlab/ukbrest/blob/master/Dockerfile) to see how it is setup, particularly to environment variables `WEB_CONCURRENCY ` and `GUNICORN_CMD_ARGS` to change the number of workers (4 by default) and other Gunicorn options, respectively.


## Using Flask
If for some reason you don't want to use the ukbREST Docker image, then you can run the code directly in your Python environment. Here we show how to run ukbREST using Flask directly, which is intended for testing purposes. If you want to run this in a production environment, then it could be better to use Gunicorn (see below).

Assuming you already followed the [installation instructions](https://github.com/hakyimlab/ukbrest/wiki/Installation-instructions), you can simply run:

```
$ python ukbrest/app.py --db-uri postgresql://test:test@localhost:5432/ukb
```

You can run the `app.py` script only with the `--help` parameter to see the options you can specify. Other options here are `--users-file` (the path of a YAML file with a list of users, thus this enables HTTP Basic Auth), and `--ssl-mode` (which enables SSL with Flask in adhoc mode). We'll show examples of these below with Gunicorn, and later using the ukbREST Docker image when [loading real UK Biobank data](https://github.com/hakyimlab/ukbrest/wiki/Load-real-UK-Biobank-data).


## Using Gunicorn
[Gunicorn](http://gunicorn.org/) is a python WSGI HTTP Server ready for production purposes. In this case, you specify HTTP related parameters using Gunicorn arguments, and ukbREST options using environmental variables.

Assuming you are located in the repository folder and you activated your `ukbrest` python environment (`conda activate ukbrest`), you can run these commands:
```
$ export UKBREST_DB_URI="postgresql://test:test@localhost:5432/ukb"
$ gunicorn \
  --log-file=- \
  -k eventlet \
  --workers=4 \
  --timeout 10000 \
  -b 0.0.0.0:5000 \
  ukbrest.wsgi:app
[2018-07-23 17:07:13 -0500] [51182] [INFO] Starting gunicorn 19.7.1
[2018-07-23 17:07:13 -0500] [51182] [INFO] Listening at: http://0.0.0.0:5000 (51182)
[2018-07-23 17:07:13 -0500] [51182] [INFO] Using worker: eventlet
[2018-07-23 17:07:13 -0500] [51185] [INFO] Booting worker with pid: 51185
[...]
```

If you compare the environment variable `UKBREST_DB_URI` specified here with the one used when running the [ukbREST docker image](#using-the-ukbrest-docker-image-1), you'll notice just one difference: the host here is `localhost`, while with the ukbREST container must be `pg` (the name of the PostgreSQL container).

Two common features you would probably like in a real scenario is **authentication** (to specify a list of users authorized to access the data) and **SSL encryption**. At the moment, ukbREST has support for both features, but regarding the former only HTTP Basic Authentication is supported. This means that *you should activate also SSL when using authentication* since with HTTP Basic Auth send the user and password in cleartext.

### HTTP Basic authentication
To activate HTTP Basic authentication with Gunicorn you have to use environmental variables. This is the same if using the ukbREST docker image, where you set the variables using the `-e` docker option.

You first need a users file. Let's assume you havea file stored in `/tmp/users` with this content:
```
user1: password1
user2: password2
```

Then you run ukbREST with this command:
```
$ export UKBREST_DB_URI="postgresql://test:test@localhost:5432/ukb"
$ export UKBREST_HTTP_USERS_FILE_PATH="/tmp/users"
$ gunicorn \
  --log-file=- \
  -k eventlet \
  --workers=4 \
  --timeout 10000 \
  -b 0.0.0.0:5000 \
  ukbrest.wsgi:app
```

TODO: here we need an example to show that this is working.

### SSL support
Generate certificate and private key (it will ask a few questions):
<pre>
$ <b>openssl</b> req -x509 -newkey rsa:4096 -nodes -out cert.pem -keyout key.pem -days 365
Generating a 4096 bit RSA private key
.......................................................................++
.....................................................................................++
writing new private key to 'key.pem'
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:<b>US</b>
State or Province Name (full name) [Some-State]:<b>Illinois</b>
Locality Name (eg, city) []:<b>Chicago</b>
Organization Name (eg, company) [Internet Widgits Pty Ltd]:<b>The University of Chicago</b>
Organizational Unit Name (eg, section) []:<b>ImLab - Section of Genetic Medicine</b>
Common Name (e.g. server FQDN or YOUR name) []:<b>127.0.0.1</b>
Email Address []:
</pre>

this certificate will be valid for 365 days; check out documentation of openssl for more options.

pay special attention to to `Common Name`, where I used the IP address of the host with the ukbREST server; clients will use this address to connect.

then you can distribute the certificate file `cert.pem` to your team members.

assuming environment variables are set:
```
$ export UKBREST_DB_URI="postgresql://test:test@localhost:5432/ukb"
$ export UKBREST_HTTP_USERS_FILE_PATH="/tmp/users"
$ gunicorn \
  --log-file=- \
  -k eventlet \
  --workers=4 \
  --timeout 10000 \
  -b 0.0.0.0:5000 \
  --certfile cert.pem \
  --keyfile key.pem \
  ukbrest.wsgi:app
```




# Query examples

## From command line
```
$ curl -G \
  -HAccept:text/csv \
  "http://127.0.0.1:5000/ukbrest/api/v1.0/phenotype" \
  --data-urlencode "columns=c101_0_0 as variable_name"

eid,variable_name
1000010,NA
1000021,0.0401
1000030,NA
1000041,0.5632
1000050,0.4852
1000061,0.1192
```

if you are querying the server and this is running with SSL, you can use ``--cacert``:
<pre>
curl -G\
  <b>--cacert cert.pem</b> \
  -HAccept:text/csv \
  "https://127.0.0.1:5000/ukbrest/api/v1.0/phenotype" \
  --data-urlencode "columns=c101_0_0 as variable_name"
</pre>

if you are also using authentication:

<pre>
curl -G\
  <b>-u user:password</b> \
  --cacert cert.pem \
  -HAccept:text/csv \
  "https://127.0.0.1:5000/ukbrest/api/v1.0/phenotype" \
  --data-urlencode "columns=c101_0_0 as variable_name"
</pre>

or just skip certificate checking with `curl` argument `-k`. This would not be a big problem, since ukbREST is meant to run privately and you and other team members supposedly trust you.

## From YAML query file