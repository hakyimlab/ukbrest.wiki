# Run PostgreSQL using Docker
Once you start Docker, run the PostgreSQL container using this script in the repository:

```
$ bash utils/scripts/run_postgresql.sh
```

When you stop it (Ctrl-C) all data will be wiped out. This is fine since this is just a test.


# Adjust PYTHONPATH
Open a different terminal, and make sure you are in in the folder where you downloaded/unpacked ukbREST, and run:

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

# Load additional files
TODO. Like Sample-QC and relatedness.

# Start ukbREST server

## Start server with Flask (for testing)
```
$ python ukbrest/app.py --db-uri postgresql://test:test@localhost:5432/ukb
```

### HTTP Basic authentication
TODO: example with http basic authentication: --users-file

### SSL support
TODO: ssl support: --ssl-mode it is assumed that you trust in yourself, so no certificate can be supplied, just adhoc; this --ssl-mode uses Flask SSL adhoc support;





 this is just for testing, for production it is better to use gunicorn


## Start server with Gunicorn (for production)
You can also run gunicorn. In this case, you need to specify all parameters using environmental variables.

```
$ export ... COMPLETE HERE
$ gunicorn \
  --log-file=- \
  -k eventlet \
  --workers=4 \
  --timeout 10000 \
  -b 0.0.0.0:5000 \
  ukbrest.wsgi:app
```

### HTTP Basic authentication
and with gunicorn: UKBREST_HTTP_USERS_FILE_PATH variable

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
gunicorn \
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
curl \
  -G -HAccept:text/csv \
  "http://127.0.0.1:5000/ukbrest/api/v1.0/phenotype" \
  --data-urlencode "columns=c101_0_0 as variable_name"
```

if you are querying the server and this is running with SSL, you can use ``--cacert``:
<pre>
curl \
  -G \
  <b>--cacert cert.pem</b> \
  -HAccept:text/csv \
  "https://127.0.0.1:5000/ukbrest/api/v1.0/phenotype" \
  --data-urlencode "columns=c101_0_0 as variable_name"
</pre>

or just skip certificate checking with `curl` argument `-k`. This would not be a big problem, since ukbREST is meant to run privately and you and other team members supposedly trust you.

## From YAML query file