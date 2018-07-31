**Page not completed yet**

# Using columns from command line

# Using ecolumns with regular expressions

```
curl -G -HAccept:text/csv "http://localhost:5000/ukbrest/api/v1.0/phenotype" --data-urlencode "columns=c21003_0_0 as age" --data-urlencode "ecolumns=c20002_0_\d+"
```

# Using a YAML file

# TODO
check code and document all possible options:
* text/plink2
* text/bgenie
* other parameters