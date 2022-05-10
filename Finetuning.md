During the "Scaling responsible MLOps with Azure Machine Learning"
breakout session you saw Bea creating some amazing training 
pipelines in AzureML. We will primarily be using the `az ml`
CLI commands to get this done. 


## AzureML CLI
There are comprehensive docs on setting up the 
[Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli).
Once installed, we need to add the `az ml` CLI extension 
([see docs](https://docs.microsoft.com/en-us/azure/machine-learning/how-to-configure-cli?tabs=public)). Most of the commands assume
you the pre-configuration of defaults as outlined in the docs:
```
az configure --defaults group=$GROUP workspace=$WORKSPACE location=$LOCATION
```


## Dataset
The following command registers the raw Homer file dataset:
```
az ml data create -f cloud/data.yml
```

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

## Components
The following commands register each AzureML component
used in the training/registration pipeline.
```
az ml component create -f components/finetune-ptca.yml
az ml component create -f components/huggingface.yml
az ml component create -f components/process.yml
az ml component create -f components/register_model.yml
```

## Pipeline

This command creates and runs the ML pipeline. The
first step is to change the target compute to match
the name of the compute cluster in your workspace.
This should be changed in the [pipeline.yml](https://github.com/Azure-Samples/locutus/blob/main/cloud/pipeline.yml)
file &mdash; change `compute: nc24rs-v3-gpu-cluster` to match
the name of your cluster, which you can find by navigating to "Compute" and then "Compute clusters" in the Azure ML UI. Now you're ready to run this 
command:

```
az ml job create -f cloud/pipeline.yml
```

This take several minutes to run (we're training and
registering a hefty language model).

## Endpoint
A couple of changes need to be made to the [deployment.yml](https://github.com/Azure-Samples/locutus/blob/main/cloud/deployment.yml) file to match the outputs in your workspace.
The first is the `model: azureml:model-gpt2:18`. This 
should be changed to the registered model name and version 
produced by the AzureML pipeline above. This is also true
for the `environment: azureml:hf-transformers-inference:2`:
as long as the environment matches the environment created
earlier this will all work. After making those changes,
the following commands create an endpoint and a deployment
in that endpoint: 
```
az ml online-endpoint create -f cloud/endpoint.yml
az ml online-deployment create -f cloud/deployment.yml --all-traffic
```

## Conference App
If you've arrived seeking to add this new endpoint to 
the [conference app](https://github.com/Azure-Samples/papiro),
there are just a few more steps needed to make it all work!
* Retrieve the new endpoint and key values
* Add them to the app settings for your Web App (the keys
  are already there, you just need to edit them with the new
  values and restart the app).

