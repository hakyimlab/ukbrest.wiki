Table of Contents
=================

   * [Table of Contents](#table-of-contents)
   * [ukbREST Installation](#ukbrest-installation)
      * [Using the ukbREST Docker image](#using-the-ukbrest-docker-image)
      * [Using a native Python environment](#using-a-native-python-environment)
   * [PostgreSQL database](#postgresql-database)

The first step to get ukbREST up and running is to decide if you want to use the [ukbREST Docker image](#using-the-ukbrest-docker-image) (recommended in most cases) or prefer to use a [native Python environment](#using-a-native-python-environment); this page describe the basic steps to get the dependencies installed for both approaches.

The second step is to [run a PostgreSQL database](#postgresql-database), which is described at the end of this page.

The third step is running ukbREST, connecting it to PostgreSQL, and load your UK Biobank (UKB) data into it. You can see how to do all this in [a separate wiki page](https://github.com/hakyimlab/ukbrest/wiki/ukbREST-on-sample-data).

Once you complete all these steps, you and other authorized users are ready to start making phenotype and genotype queries.

# ukbREST Installation
## Using the ukbREST Docker image

[Docker image](https://hub.docker.com/r/hakyimlab/ukbrest/)

## Using a native Python environment
It is really recommended to use the Docker image of ukbREST (described below) instead of a native Python environment. If you know what you are doing, for this case you will be using your local Python environment to run ukbREST and meet all external dependencies.

The first step consists in preparing a Python environment. We recommend [Miniconda](https://conda.io/miniconda.html)/[Anaconda](https://www.anaconda.com/download). Once this is installed, you can run these commands to get a new environment called `ukbrest` with all Python dependencies needed:
```
$ cd [UKBREST REPO]
$ conda env create -n ukbrest -f environment.yml
Solving environment: done

Downloading and Extracting Packages
pyyaml-3.12          |  161 KB | ###################################################### | 100%
nose-1.3.7           |  214 KB | ###################################################### | 100%
pandas-0.21.0        | 10.0 MB | ###################################################### | 100%
[...]
Preparing transaction: done
Verifying transaction: done
Executing transaction: done
#
# To activate this environment, use
#
#     $ conda activate ukbrest
#
# To deactivate an active environment, use
#
#     $ conda deactivate
```

As you can see from the above messages, before running any ukbREST script, you need to activate your newly created environment with `conda activate ukbrest`.

You also need to install a PostgreSQL client program (`psql`) and the [bgenix indexer](https://bitbucket.org/gavinband/bgen) for BGEN files. For these instructions for a Linux Debian-based system, take a look at the [Dockerfile](https://github.com/hakyimlab/ukbrest/blob/master/Dockerfile) in this repository. Keep in mind that the `bgenix` command must be visible in your `PATH`.

You should [run the unit tests](https://github.com/hakyimlab/ukbrest/wiki/Running-unit-tests) to make sure everything is working in your system.

# PostgreSQL database
We have tested ukbREST on PostgreSQL 9.6. It should run with newer versions too.