# How to use SparklyR on Azure with AZTK

This document is a guide for how to create an Apache Spark cluster for an R user. In this tutorial, we install and setup Rstudio Server. 

This guide **does not** require any knowledge about Azure or cloud infrastructure.

The goal for this tutorial is to:
- Provision a Spark cluster to use R with 
- To interact with said Spark cluster with a RStudio Server
- To achieve the above goals quickly, cheaply, and easily

For this tutorial, we assume that you have the following requirements:
- [An Azure account](https://azure.microsoft.com/en-us/?cdn=disable)
- Installed [the Azure Distributed Data Engineering Toolkit (AZTK)](https://github.com/Azure/aztk/blob/master/docs/00-getting-started.md)

## Setup AZTK

In your working directory, run `aztk spark init` to initialize AZTK. This command will create a `.aztk/` folder in your working directory. Fill out the `.aztk/secrets.yaml` file with your Azure Batch and Azure Storage account secrets. We also recommend setting your ssh-key here.

For more details, see [this section](https://github.com/Azure/aztk/blob/master/docs/00-getting-started.md)

For this tutorial, please copy the folder [`aztk/custom-scripts`](https://github.com/Azure/aztk/tree/master/custom-scripts) into your working directory. This should be located in AZTK repo that you cloned when installing AZTK. _(If you are working directly in the cloned repo, you can skip this step as the `/custom-scripts` folder is already there.)_

## Provision your cluster

### Set up your Spark cluster with the aztk/r-base Docker image and a custom script

To provision your Spark cluster for R users, you will need to edit `.aztk/cluster.yaml`. You need to set the parameters `docker_repo` and `custom_scripts` as follows:
```yaml

# .aztk/cluster.yaml

...
docker_repo: aztk/r-base:spark2.2.0
custom_scripts:
  - script: custom-scripts/rstudio_server.sh
    runOn: master
...
```
This will tell AZTK to use the __aztk/r-base__ image to build your cluster as well as configure Rstudio Server to run seamlessly after the cluster is set up. _This requires `custom-scripts/rstudio_server.sh` to be a valid path from your working directory_

Feel free to modify the other parameters as needed.

### Create cluster through command-line (recommended)

You can now run the __aztk__ cluster create command:
```sh
aztk spark cluster create --id <my_spark_cluster> --size 10 
```
This command will automatically use the contents that we modified in `.aztk/cluster.yaml` (and `.aztk/spark-defaults.conf`).

### Create cluster through R
You can also create a cluster through R, using the Rstudio's package 'reticulate'. **Note** You will still be required to have Python installed. 

``` R
library("reticulate")

aztk <- import("aztk.spark")

# set your secrets
secrets_config <- aztk$models$SecretsConfiguration(
  batch_account_name = "batch_account_name",
  batch_account_key = "batch_account_key=",
  batch_service_url = "batch_account_url",
  storage_account_name = "azure_storage_name",
  storage_account_key = "azure_storage_key"
)

# create a client
client <- aztk$Client(secrets_config)

# configure a cluster
cluster_config = aztk$models$ClusterConfiguration(
    cluster_id="aztk_sparklyr",
    vm_low_pri_count=2,
    vm_size="standard_a1"
  )

# create the cluster
cluster <- client$create_cluster(cluster_config)
```

## Interact with Sparklyr

After you've run your `aztk spark cluster create` command, you will need to wait a few minutes for your cluster to be ready.

Once it is ready, you can use the following command to ssh into your cluster's master node. This command will also port forward the necessary ports to start using RStudio Server and the standard Spark UIs:
```sh
aztk spark cluster ssh --id <my_spark_cluster>
```

Once you've ssh'ed in, you'll be in the master node of your cluster. You can open up your favorite browser and go to `localhost:8787` to use RStudio Server. We have created a default user 'rstudio' with 'rstudio' as the password.

### Connecting to your cluster
```R
library(sparklyr)

# Getting ip address of the master node
cluster_url <- paste0("spark://", system("hostname -i", intern = TRUE), ":7077")

sc <- spark_connect(master = cluster_url)
```

![rstudio server setup](https://github.com/brnleehng/aztk-sparklyr/blob/master/rstudio_session.png)

Once you've connected to your sparklyr, you can visit `localhost:8080` to see the SparkUI and monitor the state of your cluster.

For more information about using sparklyr, here's the [link](https://spark.rstudio.com/).