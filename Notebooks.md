In the "Scaling responsible MLOps with Azure Machine Learning"
breakout session you saw Abe working with several notebooks.
This will guide you through how to set those up.

## Setup
Head over to [ml.azure.com](https://ml.azure.com) and click
on the "Notebooks" feature:

![Notebooks](images/notebooks/notebooks.png)

Once there create a new folder to store all of our work:

![Create Folder](images/notebooks/create_folder.png)

Perform the following actions:
1. Create a new folder
2. Upload [model.ipynb](https://github.com/Azure-Samples/locutus/blob/main/model.ipynb) file and [train.ipynb](https://github.com/Azure-Samples/locutus/blob/main/train.ipynb) using the "Upload Files" feature
3. Create a folder called "data"
4. Upload the [data files](https://github.com/Azure-Samples/locutus/tree/main/data/homer) ([6130-0.txt](https://github.com/Azure-Samples/locutus/blob/main/data/homer/6130-0.txt), 
[homer.json](https://github.com/Azure-Samples/locutus/blob/main/data/homer/homer.json), and [pg1727.txt](https://github.com/Azure-Samples/locutus/blob/main/data/homer/pg1727.txt))

When done your file structure should look like this:

![File Structure](images/notebooks/notebook_files.png)

## Initial Model

Once you open up the `model.ipynb` file make sure you set the kernel to `Python 3.8 - Pytorch and Tensorflow`:

![Notebook Kernel](images/notebooks/kernel.png)

After setting the kernel you should be able to run the entire notebook (this one only takes a few minutes):

![Model Notebook](images/notebooks/model.png)

## Finetuning

The `train.ipynb` notebook has the code to finetune GPT-2 using
the Iliad and the Odyssey written by Homer. The training takes
about 2 hours to complete end-to-end and looks something like
this when running (make sure to select the `Python 3.8 - Pytorch and Tensorflow` kernel as described [above](https://github.com/Azure-Samples/locutus/wiki/Notebooks#initial-model)):

![Training Notebook](images/notebooks/train.png)



## Summary

In this exercise you ran two notebooks that downloaded
and executed the GPT-2 model from HuggingFace. Then
you finetuned the model with the writings of Homer.

