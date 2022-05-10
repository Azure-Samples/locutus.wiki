During the "Scaling responsible MLOps with Azure Machine Learning"
breakout session you saw Bea creating some amazing training 
pipelines in AzureML. We will primarily be using the `az ml`
CLI commands to get this done. 


## AzureML CLI
There are comprehensive docs on setting up the 
[Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli).
Once installed, we need to add the `az ml` CLI extension 
([see docs](https://docs.microsoft.com/en-us/azure/machine-learning/how-to-configure-cli?tabs=public)). The commands in this page assume
that you configured your default resource group, workspace, and location, which you can do with the following command:
```
az configure --defaults group=$GROUP workspace=$WORKSPACE location=$LOCATION
```

If you're not quite sure what to set these variables to, check your current defaults in the Azure ML Studio. This is what I see:

<img width="269" alt="image" src="https://user-images.githubusercontent.com/882699/167738075-2357f1a1-5e9c-4586-85f0-161bfc483813.png">


And this is how I configured my defaults:

<img width="854" alt="image" src="https://user-images.githubusercontent.com/882699/167737728-e7d57fcf-82f7-47f9-92c5-d841351e731e.png">


## Dataset
The following command registers the raw Homer file dataset:
```
az ml data create -f cloud/data.yml
```

You can verify that the dataset has been created using the Azure ML Studio:

<img width="544" alt="image" src="https://user-images.githubusercontent.com/882699/167732860-f74d3403-3b8d-4770-94c1-8d1c29d1d87c.png">


## Environment
There are two environment yml files in the project, one for the accelerated container, and another one for the normal one. The pipeline uses both.

```
az ml environment create -f environments/ptca-train/ptca_train.yml
```
and 
```
az ml environment create -f environments/base-train/base_train.yml
```
These commands can take a bit of time (since containers are being built).

Verify that they were created in the Azure ML Studio:

<img width="670" alt="image" src="https://user-images.githubusercontent.com/882699/167732832-2c3614f3-8059-4f92-9003-d39d22b33d25.png">


## Components
The following commands register each AzureML component
used in the training/registration pipeline.
```
az ml component create -f components/finetune-ptca.yml
az ml component create -f components/huggingface.yml
az ml component create -f components/process.yml
az ml component create -f components/register_model.yml
```

You can verify these were created by checking the Azure ML Studio:

<img width="706" alt="image" src="https://user-images.githubusercontent.com/882699/167741022-575f4028-d848-406d-9480-4ab41e677f20.png">


## Pipeline

This command creates and runs the ML pipeline. The
first step is to change the target compute to match
the name of your compute cluster.
Go to the [pipeline.yml](https://github.com/Azure-Samples/locutus/blob/main/cloud/pipeline.yml)
file and change `compute: nc24rs-v3-gpu-cluster` to match
the name of your cluster, which you can find by navigating to "Compute" and then "Compute clusters" in the Azure ML UI. Now you're ready to run this 
command:

```
az ml job create -f cloud/pipeline.yml
```

This take several minutes to run (we're training and
registering a hefty language model).

You can check progress by going to the "Experiments" section in the Azure ML Studio, and clicking on the experiment name:

<img width="719" alt="image" src="https://user-images.githubusercontent.com/882699/167733010-b0e74595-ad97-4899-9d7b-b12e381dbd25.png">
