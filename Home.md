This tutorial is designed to get you up and running with the 
end-to-end sample show at Microsoft BUILD 2022. This section
is devoted to setting up your Azure Machine Learning Workspace

## Prerequisites

Generally, it is easier to run these exercises in the cloud (given that part
of the exercise is creating custom environments). If you want to run these
things locally you need to have either a virtual or [conda](https://docs.conda.io/en/latest/) environment that
supports PyTorch. 

Other requirements are:
* An Azure subscription that you have the `Owner` Role to create resources.
* [PowerShell v5.0+](https://docs.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.2)
* [Azure Command-Line Interface (az-cli) v2.36.0+](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)

## Setup
Setup has been greatly simplified by the inclusion of bicep 
templates that will correctly set up your AzureML Workspace
and create two compute types needed for the other portions
of the sample.

The following steps will accomplish this task:

1. Clone the repo
2. Login to your azure account using the Azure CLI (this will open a browser and ask for credentials - the output will be the list of subscriptions available in your account):
```
az login
```
3. Select your default subscription (from the output subscription list from above):
```
az account set --subscription <YOUR_SUB_GUID>
```
4. Run this PowerShell Command with the desired name of your
   app (something unique) and the desired [Azure Region](https://azure.microsoft.com/en-us/global-infrastructure/services/?products=machine-learning-service&regions=asia-pacific-east,asia-pacific-southeast,australia-central,australia-east,australia-southeast,brazil-south,canada-central,canada-east,central-india,china-east,china-east-2,china-non-regional,china-north,china-north-2,china-north-3,europe-north,europe-west,france-central,germany-west-central,japan-east,japan-west,korea-central,norway-east,south-africa-north,south-india,sweden-central,switzerland-north,uae-north,united-kingdom-south,united-kingdom-west,us-central,us-east,us-east-2,us-north-central,us-south-central,us-west,us-west-2,us-west-3,us-west-central,non-regional)
```
./provision.ps1 -name <YOUR_APP_NAME> -location <LOCATION|i.e. westus2>
```

If you get an error saying that a resource deployment operation failed because you don't have enough quota for the Standard NC family of compute, you can follow the [instructions in the docs](https://docs.microsoft.com/en-us/azure/machine-learning/how-to-manage-quotas#request-quota-increases) to increase your quota.

This runs a simple [PowerShell script](https://github.com/Azure-Samples/locutus/blob/main/provision.ps1) 
that calls an `az` CLI command to provision the resources 
needed to create and run and AzureML workspace.
The process should look something like this while it is running:

![Setup Working](images/home/setup_working.png)

Successful completion of the process looks like this:

![Setup Complete](images/home/setup_complete.png)

 ## Workspace

Once this is done you will have a brand new AzureML workspace
where you can can complete any of the subsequent tasks. To
get started head over to [ml.azure.com](https://ml.azure.com)
and open your workspace.

![Initial Workspace](images/home/initial_workspace.png)

There should be two alerts in your newly created workspace:
these correspond to the successful creation of your compute
environments needed to accomplish the other tasks. 

![Workspace Alert](images/home/workspace_alert.png)

In my case, these compute environments are called 
`compute-6lff` and `cluster-6lff`. These names will
be similar to the compute names created in your environment
and can be accesses by clicking on the "Compute" link.
There are two tabs there that will show you the names
of your Compute Instance (for working with Notebooks)
and your Compute Cluster (for running longer ML Pipelines):

![Workspace Compute](images/home/workspace_compute.png)

## Summary

In this exercise you created and AzureML Workspace and 
associated compute environments. Feel free to look around
or head over to another task which interests you!
