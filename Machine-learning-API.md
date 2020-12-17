# Setup

To create a machine learning API project, run `emily build ml-api` which will start the creation of the project. Before it can start however you will be prompted with questions on how to configure the project. Alternatively, you can provide one or more of these configurations through flags. Details on these flags can be found by running `emily build ml-api --help`.  
[[images/ml-api/help.PNG]]  
In this guide we will run `emily build ml-api` without any flags set.  

1. Initially you will be asked what the project name should be. In this example it will name it `my_ml-api_project` and hit enter.  
[[images/ml-api/name.PNG]] 
2. You will now be asked which Emily image you want to use. An image is a collection of all the software libraries that will be available when developing your application in Emily. The slim Emily image does not contain libraries that are often used in deep learning, such as PyTorch, however it is much smaller than the full Emily image, which does contains libraries for deep learning. Use the `arrow keys` to select which image you want and press `enter`. For this example we will select full.  
[[images/ml-api/image.PNG]]  
   1. If you choose the full Emily image, and you are on a Linux based system, you will be asked whether you want the project to have GPU and Nvidia CUDA support. This means that you can use your graphics card as additional processing power, which is often useful for computationally heavy deep learning tasks such as computer vision. Select the option that you want and press `enter`.  
[[images/setup-project/setup-project2.png]]
3. Next you will be asked if you want to mount a local drive to the Emily container you are creating. This allows you to move data into the Emily container so that it can be easily used in the created Emily project. Press `y` if you want to mount local data to the project, and `n` if you do not.  
[[images/pure/mount.PNG]]  
   1. If you said yes to mounting data, you will be prompted for the path to mount. Let's say your data is in a folder called data in the current directory. In this case, you would write `data`.  
[[images/pure/mount2.PNG]]  
4. Then you will be asked whether you want to automatically start VSCode and Docker now and open your project. If you do simply press `Y`. If not, you can press `n` and start these manually later using `emily open`.  
[[images/pure/autostart.PNG]]  
5. Lastly, you will be asked if you want the default or advanced machine learning(ML) setup(see the image below).  
[[images/ml-api/default_setup.PNG]]  
   1. If you choose the default setup, the project will contain endpoints for both training, evaluation and prediction, along with template code for each endpoint. The template code and endpoints will be explained in [Contents](#contents) and [Usage](#usage). For this example we will choose the default setup.  
   2. If you choose the advanced setup you will be prompted to select which endpoints you desire(see the image below).  
[[images/ml-api/advanced_setup.PNG]]  
Simply use the `arrow keys` to go to the endpoints you desire and select them by pressing `space`. When you have made your selections press `enter`.
6. When the project is opened in VSCode the following prompts might pop up in the bottom right corner.  
[[images/pure/pure-rebuild2.PNG]]  
[[images/pure/pure-reload.PNG]]  
In that case click _Rebuild_ and _Reload Window_, respectively.  

# Contents
The newly created project will now contain the files shown in the image below.  
[[images/ml-api/contents.PNG]]  
Notably it has a `data` folder which was mounted during setup, a python file called `api.py` and a folder named `ml`.
The `ml` folder contains the files shown in the image below(assuming that you have chosen the default setup).  
[[images/ml-api/ml-contents.PNG]]  

## Structure of the Emily Machine learning API
A default machine learning Emily project consists of six different parts:

[[images/emily-overview.png]]

The API exposes endpoints for training, evaluation and prediction. When these endpoints are called, the API calls the corresponding `train()`, `evaluate()`, and `predict()` methods on their respective classes. However, this is done through the Emily class, which is a wrapper class that contains an instance of the Trainer, Evaluator, and Predictor classes. These three classes each make use of the Model class, which handles sending data into a model through the `forward()` method, as well as saving and loading a model.

The train and evaluate endpoints are mostly for the development phase of a machine learning project, as they let you train a model and see how well it performs on test data, making modifications to the model and the training methods as you go along, in order to improve the evaluation score. Once a model has been trained that performs well enough, the predict endpoint allows you to make predictions from new data based on this model. This is usually the part of the API that will be used in production.

## Python scripts
The six parts of an Emily machine learning project correspond to six different python scripts:
1. [[api.py]]: This file defines the endpoints which can be called in the Emily API. By default, the three main endpoints are train, evaluate, and predict, which call the corresponding classes. These are used, respectively, to train a model, evaluate a model, and use a model to predict.
2. [[emily.py]]: The Emily class is a wrapper class. When calls are made to the API, the API calls the Emily class, which in turn calls methods on the Evaluator, Predictor, or Trainer class, depending on what API call was made. You should not need to make any modifications to the Emily class.
3. [[model.py]]: The Model class determines what kind of model is used in your Emily project. There are a myriad of models used in AI, such as neural networks, decision trees, support vector machines, and linear regression, to name a few. You must choose a model and make sure that the Model class inherits from the relevant model class.
4. [[trainer.py]]: The Trainer class trains a model from training data, and saves this model so that it can later be used for evaluation by the Evaluator class and for prediction by the Predictor class.
5. [[evaluator.py]]: The Evaluator class handles the evaluation of a trained model, i.e. assigning a score to a given model, indicating how well this model performs on test data. You will need to choose how you want to evaluate a model, and implement the chosen method in the Evaluator class.
6. [[predictor.py]]: The Predictor class uses the Model class to make predictions from new data.

# Usage
You can now start the API by executing the following command from the terminal in VSCode:
```
python api.py
```
Given that you have not changed the _host IP_ and _host port_ form the default settings you should see:
```
Serving on http://0.0.0.0:4242
Serving on http://[::]:4242
``` 
You can now call the standard API endpoints outlined in the [[API guide|API#usage]].  
You are also able to call the three machine learning endpoints train, evaluate and predict. These endpoints take `POST` requests meaning you must provide/post some information when you make your request. 

## Train
Firstly you can call the `/api/train` endpoint by running the following command from a bash terminal:
``` 
curl --location --request POST '127.0.0.1:4242/api/train?dataset_path=<path to train dataset>&save_path=<path to model save>'
``` 
Here you must replace `<path to train dataset>` with the path to the desired dataset to be trained on and `<path to model save>` with the path to the location in which the model must be saved when the training is done. For now you can provide any paths e.g.:
``` 
curl --location --request POST '127.0.0.1:4242/api/train?dataset_path=data/train_dataset.sav&save_path=data/model.sav'
``` 
or alternatively using [Postman](https://www.postman.com/) send a POST request to `127.0.0.1:4242/api/train` with the `Params` key/value pairs `dataset_path|data/train_dataset.sav` and `save_path|data/model.sav`. This should return:
```json
{
    "result": null
}
``` 
as the template is not yet set up to perform any operation. For more information on the training template and endpoint see [[trainer.py]] and [[api.py]], respectively.

## Evaluate
Firstly you can call the `/api/evaluate` endpoint by running the following command from a bash terminal:
``` 
curl --location --request POST '127.0.0.1:4242/api/evaluate?dataset_path=<path to test dataset>&model_path=<path to model>'
``` 
Here you must replace `<path to test dataset>` with the path to the desired dataset to be evaluated on and `<path to model>` with the path to the location of the model to be evaluated. For now you can provide any paths e.g.:
``` 
curl --location --request POST '127.0.0.1:4242/api/evaluate?dataset_path=data/test_dataset.sav&model_path=data/model.sav'
``` 
or alternatively using [Postman](https://www.postman.com/) send a POST request to `127.0.0.1:4242/api/evaluate` with the `Params` key/value pairs `dataset_path|data/test_dataset.sav` and `model_path|data/model.sav`. This should return:
```json
{
    "result": null
}
``` 
as the template is not yet set up to perform any operation. For more information on the evaluation template and endpoint see [[evaluator.py]] and [[api.py]], respectively.

## Predict
Firstly you can call the `/api/predict` endpoint by running the following command from a bash terminal:
``` 
curl --location --request POST '127.0.0.1:4242/api/predict?sample=<some sample>&model_path=<path to model>'
``` 
Here you must replace `<some sample>` with some value and `<path to model>` with the path to the location of the model to be used to predict on the sample. For now you can provide any sample and model path e.g.:
``` 
curl --location --request POST '127.0.0.1:4242/api/predict?sample=10&model_path=data/model.sav'
``` 
or alternatively using [Postman](https://www.postman.com/) send a POST request to `127.0.0.1:4242/api/predict` with the `Params` key/value pairs `sample|10` and `model_path|data/model.sav`. This should return:
```json
{
    "result": 10
}
``` 
as the template is not yet set up to perform any operation and simply returns the input sample. For more information on the prediction template and endpoint see [[predictor.py]] and [[api.py]], respectively.