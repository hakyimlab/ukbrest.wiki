You can run ukbREST in your machine natively or using our Docker image (which is recommended in most cases, since everything is already installed and ready to use).

# Native installation

In this case you will be using your local Python environment to run ukbREST and meet all external dependencies.

The first step consists in preparing a Python environment. We recommend Miniconda](https://conda.io/miniconda.html)/[Anaconda](https://www.anaconda.com/download).

Once Miniconda/Anaconda is installed, you can run these commands to get a new environment called `ukbrest` with all python dependencies:
```
$ cd [UKBREST REPO]
$ conda env create -n ukbrest -f environment.yml
```


# Docker image

[Docker image](https://hub.docker.com/r/hakyimlab/ukbrest/)