During the "Scaling responsible MLOps with Azure Machine Learning"
breakout you saw and endpoint created that created heroic marketing
copy in the style of Homer (not Simpsons). If you want to skip
the model training and want to get straight to deploying this new
model then this is the right place!

## Setting up AzureML CLI
There are comprehensive docs on setting up the 
[Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli).
Once installed, we need to add the `az ml` CLI extension 
([see docs](https://docs.microsoft.com/en-us/azure/machine-learning/how-to-configure-cli?tabs=public)). Most of the commands assume
you the pre-configuration of defaults as outlined in the docs:
```
az configure --defaults group=$GROUP workspace=$WORKSPACE location=$LOCATION
```
In my case:

![Setup CLI Defaults](images/mir/setup.png)

## Deployment Environment
The first step is to have the right environment. To do this, run the 
following command:
```
az ml environment create --name hf-transformers-inference --version 1 --conda-file conda_inference.yml --image mcr.microsoft.com/azureml/openmpi4.1.0-cuda11.0.3-cudnn8-ubuntu18.04
```
You will see something like this:

![Deployment Environment](images/mir/env_started.png)

This will kick start the build of the actual environment.
You can view the progress of that in the AML Portal (should
take about 9-10m):

![Deployment Environment](images/mir/env_creating.png)

If you click into the environment you can view the build
log as the environment is created.

## Download and Register Model
Since this part of the exercise is to deploy our 
fine-tuned model (and not train), we need to download
and register the model ourselves. 

To download the model run the following:
```
./download_model.ps1
```

This will download a zip file and extract the model files
to thr `./model` directory.

The next step is to register the model:
```
az ml model create --name model-gpt2 --version 1 --local-path ./model
```
You should see something like this:

![Model Registered](images/mir/model_registered.png)

This model should now also be available in your registry:

![Model in Portal](images/mir/portal_model.png)


## Endpoint Creation
The first step is to create the endpoint. This can be done
using the following command:
```
az ml online-endpoint create --name <YOUR_UNIQUE_NAME> --auth-mode key
```
Here's what I used:
```
az ml online-endpoint create --name grippityep --auth-mode key
```
Here's what my output looks like:

![Endpoint Creation](images/mir/endpoint.png)

## Deployment
Endpoints in AzureML can containe many deployments. These
deployments can also have different percentages of the 
traffic directed to each of them. In order to match
what you have in your workspace, a couple of changes 
need to be made to the [deployment.yml](https://github.com/Azure-Samples/locutus/blob/main/cloud/deployment.yml) file.
The first is the `model: azureml:model-gpt2:18`. This 
should be changed to the registered model name and version 
produced above (likely `model: azureml:model-gpt2:1`). 
This is also true for the `environment: azureml:hf-transformers-inference:2`:
as long as the environment matches the environment created
earlier this will all work (it is likely `environment: azureml:hf-transformers-inference:1`). Finally, we need
to change the `endpoint_name` to match what you named it
above (I named mine `grippityep`).

After making those changes,
the following commands create an endpoint and a deployment
in that endpoint: 

(Still working on this one)

```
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