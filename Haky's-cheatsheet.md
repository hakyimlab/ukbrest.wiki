this document is slowly being organized

### to log in to the VM

First log into bionimbus head node with your era commons id, in my case that is haeky2.
> ssh -A -Y haeky2@bionimbus-pdc.opensciencedatacloud.org

To make login easier add the following to ~/.ssh/config 

```Host bionimbus
 HostName bionimbus-pdc.opensciencedatacloud.org
 IdentityFile ~/.ssh/hki_imac
 User haeky2
```
Again haeky2 should be your era commons and .ssh/hki_imac should be the path and name of your private key

### to see list of currently running virtual machines (VM)
> nova list 

### to log into the VM using the IP address after the @
> ssh -A -Y ubuntu@ipaddress
Or other user if it was created. ubuntu is the default user with sudo privilege
> ssh -A -Y haky@ipaddres

### to list volumes
 > df -h 

### add following to .bashrc(?)

```
# Bionimbus proxy
export no_proxy="bionimbus-objstore.opensciencedatacloud.org"
function with_proxy() {
\
     PROXY='http://cloud-proxy:3128'
     http_proxy="${PROXY}" https_proxy="${PROXY}" $@
}

alias awss3="aws s3  --profile bionimbus --endpoint-url https://bionimbus-objstore.opensciencedatacloud.org"

alias mq='hg -R "$(hg root)/.hg/patches"'

```

### to rsync to VM, need to open an ssh tunnel to the VM

from my Mac (local computer) 
> ssh -A bionimbus -L 22222:172.16.178.29:22

> rsync -aP -n -e "ssh -p 22222" /Volumes/latest/ ubuntu@localhost:/mnt/

### to run Rstudio also need to open a ssh tunnel

> ssh -A bionimbus -L 8787:172.16.178.29:8787

go to http://localhost:8787/ on browser


### Byobu shortcut keys
https://help.ubuntu.com/community/Byobu
￼
### to installing miniconda on Mac OS follow instructions 
described [here](https://conda.io/docs/user-guide/install/macos.html)

##conda config --add channels conda-forge
> conda config --append channels conda-forge (append better than add says milton)

> cat ~/.condarc

> source activate awscli

> conda install awscli==1.11.63

*default version of awscli throws error `EOF occurred in violation of protocol (_ssl.c:590)`*

> conda create --name awscli
> source activate awscli
> conda install awscli==1.11.63


### to download bionimbus data to local disk

> awss3 sync s3://uk-biobank.hakyimlab.org/data/v2/dosages/hrc_hapmap/ .

`awss3 defined above`

> awss3 ls s3://uk-biobank.hakyimlab.org/data/v2/dosages/hrc_hapmap/ 

s3://uk-biobank.hakyimlab.org/experiments/iges2017_pathwayXcan/results/


###Upload to s3 ukbiobank

awss3 sync .  s3://uk-biobank.hakyimlab.org/data/v2/pheno/subsets/  --exclude '*' --include '*long.csv' --exclude 'old/*'

### access imputed germline data in bionimbus

need to add to ~/.aws/credentials
```
[cleversafe]
aws_access_key_id = w4U8LQ43klEh6LyjbEzh        
aws_secret_access_key = oR1TwVSQ3NywME8osEEqIg8ADhT1khlvX0FUkCT3
```

> aws s3 ls s3://GTEx --profile cleversafe --endpoint-url https://bionimbus-objstore-cs.opensciencedatacloud.org


### activate awscli env

> miniconda (esto agrega conda al path)

> conda env list

> source activate awscli



Subset script
1. Esto simplemente copia todo el archivo:
`python ukb_csv_subset.py ukb7948.csv test.csv`
2. Copia todos los samples pero con las columnas especificadas:
`python ukb_csv_subset.py ukb7948.csv test.csv --data-fields "40006-\d+\.\d+"`
3. Copia ciertos samples (en el archivo `list_ids` con esas columnas:
python ukb_csv_subset.py ukb7948.csv test.csv --eid-list-file list_ids --data-fields "40006-\d+\.\d+"

Add bionimbus access key to credentials

### Ssh to my office iMac
ssh haky@128.xxx HKI-iMac2016


### SSH tunnel to run ukbrest

```- first, you have to create the ssh tunnel: `ssh haeky2@bionimbus -L 5000:172.16.155.28:5000`
- just leave the ssh session open
- in another terminal, in your local machine, you can access ukbrest in host `localhost` and port `5000` like this: 
    - `curl -G -HAccept:text/csv "http://localhost:5000/ukbrest/api/v1.0/phenotype" --data-urlencode "columns=c21003_0_0 as age" --data-urlencode "ecolumns=c20002_0_\d+" > data.csv`
- with that one you get the age data field, and all data fields that match the regular expression `c20002_0_\d+`
- that is, all 29 array columns of data field 20002
- (note that to specify a regular expression you have to use `ecolumns`, and for common data field selection you use `columns`)
```
    - `curl -G -HAccept:text/csv "http://localhost:5000/ukbrest/api/v1.0/phenotype" --data-urlencode "columns=c21003_0_0 as age" --data-urlencode "ecolumns=c3786__\d+_\d+" > data.csv`