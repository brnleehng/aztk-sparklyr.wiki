# How to use SparklyR on Azure with AZTK

This document is a guide for how to create an Apache Spark cluster for the PySpark user. In this tutorial, we install and setup Anaconda3-5.0.0 (python3.6.2), a Jupyter Notebook, and (optionally) mmlspark for you. 

This guide **does not** require any knowledge about Azure or cloud infrastructure.

The goal for this tutorial is to:
- Provision a Spark cluster to use PySpark with 
- To interact with said Spark cluster with a Jupyter Notebook
- To achieve the above goals quickly, cheaply, and easily

For this tutorial, we assume that you have the following requirements:
- [An Azure account](https://azure.microsoft.com/en-us/?cdn=disable)
- Installed [the Azure Distributed Data Engineering Toolkit (AZTK)](https://github.com/Azure/aztk/blob/master/docs/00-getting-started.md)

## Setup AZTK

In your working directory, run `aztk spark init` to initialize AZTK. This command will create a `.aztk/` folder in your working directory. Fill out the `.aztk/secrets.yaml` file with your Azure Batch and Azure Storage account secrets. We also recommend setting your ssh-key here.

For more details, see [this section](https://github.com/Azure/aztk/blob/master/docs/00-getting-started.md)

For this tutorial, please copy the folder [`aztk/custom-scripts`](https://github.com/Azure/aztk/tree/master/custom-scripts) into your working directory. This should be located in AZTK repo that you cloned when installing AZTK. _(If you are working directly in the cloned repo, you can skip this step as the `/custom-scripts` folder is already there.)_

## Provision your cluster

### Set up your Spark cluster with the aztk-python Docker image and a custom script

To provision your Spark cluster for Pyspark, you will need to edit `.aztk/cluster.yaml`. You need to set the parameters `docker_repo` and `custom_scripts` as follows:
```yaml

# .aztk/cluster.yaml

...
docker_repo: jiata/aztk-python:0.1.0-spark2.2.0-python3.6.2
custom_scripts:
  - script: custom-scripts/jupyter.sh
    runOn: master
...
```
This will tell AZTK to use the __aztk-python__ image to build your cluster as well as configure Jupyter Notebook to run seamlessly after the cluster is set up. _This requires `custom-scripts/jupyter.sh` to be a valid path from your working directory_

Feel free to modify the other parameters as needed.

### (Optional) Set up [mmlspark](https://github.com/Azure/mmlspark)

To install __mmlspark__, you will need to add the following line into at the end of `.aztk/spark-defaults.conf`:
```conf
...
spark.jars.packages    Azure:mmlspark:0.10 
...
```

### Create cluster

You can now run the __aztk__ cluster create command:
```sh
aztk spark cluster create --id <my_spark_cluster> --size 10 
```
This command will automatically use the contents that we modified in `.aztk/cluster.yaml` (and `.aztk/spark-defaults.conf`).

## Interact with PySpark

After you've run your `aztk spark cluster create` command, you will need to wait a few minutes for your cluster to be ready.

Once it is ready, you can use the following command to ssh into your cluster's master node. This command will also port forward the necessary ports to start using Jupyter and the standard Spark UIs:
```sh
aztk spark cluster ssh --id <my_spark_cluster>
```

Once you've ssh'ed in, you'll be in the master node of your cluster. You can simply type `pyspark` to get going.
![PySpark-Shell](https://github.com/Azure/aztk/blob/master/docs/misc/PySpark%20Shell%20(wiki).png)

Once you've ssh'ed in, you can also visit `localhost:8080` to see the SparkUI and monitor the state of your cluster.

### Interact with Jupyter Notebook

Optionally, you can use Jupyter Notebook to interact with your cluster. On your local machine, open up your favorite browser and go to `localhost:8888` to use Jupyter. When creating a new file, select __PySpark__ to automatically load your SparkSession into the variable `spark`.

![jupyter setup](https://github.com/Azure/aztk/blob/master/docs/misc/PySpark%20Jupypter%20(wiki).png)

### (Optional) Start using mmlspark!

In your Jupyter Notebook, you can start using mmlspark by simply importing the library:

```python
import mmlspark
...
```
