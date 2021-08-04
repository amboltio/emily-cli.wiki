# Overview 
This guide will show you how to predict house prices via a simple linear regression model in the Emily framework. The full code is available at the [github repository](https://github.com/amboltio/emily-cli/tree/main/tutorials/house-price-prediction).

If you just want to jump ahead and run this demo, a short tutorial for getting started is available here: [House Price Prediction](https://github.com/amboltio/emily-cli/tree/main/demos/house-price-prediction).

# Table of contents
1. [Problem](#problem)
2. [Result](#result)
3. [Compatible Emily version](#compatible-emily-version)
4. [Recommended theory](#recommended-theory)
   1. [Theory 1](#theory-1)
   2. [Theory 2](#theory-2)
5. [Data](#data)
   1. [Get the data](#get-the-data)
   2. [Data overview](#data-overview)
   3. [Data preparation](#data-preparation)
6. [Implementation](#implementation)
   1. [Create an Emily project](#create-an-emily-project)
   2. [Project setup](#project-setup)
7. [FastAPI Docs](#fastapi-docs)
8. [Testing the API](#testing-the-api)
   1. [Using Curl](#using-curl)
   2. [Using Postman](#using-postman)
9. [Improving the model](#improving-the-model)
   1. [Suggestion 1](#suggestion-1)
   2. [Suggestion 2](#suggestion-2)
10. [Deployment](#deployment)
11. [App](#app)

# Problem

# Result

# Compatible Emily version 

This guide was made with Emily version 0.2.5

# Recommended theory

## Theory 1

## Theory 2

# Data 

## Get the data
We will be working with the King County housing dataset which can be downloaded [here](https://www.kaggle.com/harlfoxem/housesalesprediction). 

## Data overview
The dataset contains 21613 entries and 20 attributes for each entry. The attributes we will look at in this guide are `sqft_living`, which denotes the indoor living area in square feet, `condition`, which is a value from 1 to 5 indicating the condition of the house, `yr_built`, which denotes the year in which the house was built, and `price`, which denotes the price of the house. Download and extract this dataset into a folder called `house-price-data`.

## Data preparation
For the purpose of this guide, we will need to split the data into two parts: a training dataset and a test dataset. To do this we will make a small python script which uses the [pandas](https://pandas.pydata.org/) library to read and save the dataset, and the [sklearn](https://scikit-learn.org/stable/) method `train_test_split` to do the splitting of the data. Make a file called `split.py` in the `data` folder where you saved the dataset, and write the following in that file.
```python
import pandas as pd
from sklearn.model_selection import train_test_split

data = pd.read_csv("kc_house_data.csv")

train, test = train_test_split(data, test_size=0.2)

train.to_csv(r'train_data.csv', index=False)
test.to_csv(r'test_data.csv', index=False)
```
Run the script in a terminal by typing `python split.py` or `python3 split.py`, depending on your python installation, and you should see two new files in your `house-price-data` folder called `train_data.csv` and `test_data.csv`.

# Implementation 

The project is implemented using the Emily platform. 

## Create an Emily project
Now that the data has been made ready, we can create the Emily project. See [[How to build an Emily project]] for more details. Open a terminal and write `emily build ml-api house-price-prediction` to make an Emily project called `house-price-prediction`. Select the slim image, and say no to GPU and CUDA support. When asked whether you want to mount data, select yes, and enter the path to the `house-price-data` folder that you created in the previous step. For example, if the `house-price-data` folder was created in the `Documents` folder, type `/home/user/Documents/house-price-data` when prompted. Finally, agree to have VS Code and Docker automatically start.

## Project setup
Now that the Emily project is created and ready, let's go through each of the files in the Emily framework and see what needs to be changed.

### [[api.py]]
Since we will be making use of not one but three features to predict house prices, we need to change the predict endpoint in the API 
slightly, so that it accepts three inputs instead of just a single sample.
```python
class PredictItem(BaseModel):
    sqft_living: str
    condition: str
    yr_built: str
    model_path: str


@app.post('/api/predict')
def predict(item: PredictItem):
    return {'result': emily.predict(item)}
```

### [[emily.py]]
No changes are needed in this file, so we can leave it as it is.

### [[model.py]]
In this file, we will specify that we want to use a linear regression model. Furthermore, we need to implement a way to save and load models. For the linear regression model, we want to import the LinearRegression model from [sklearn](https://scikit-learn.org/stable/). For saving and loading, we will use the [pickle](https://docs.python.org/3/library/pickle.html) library. To do this, add the following to the beginning of the file.
```python
import pickle
from sklearn.linear_model import LinearRegression
```
After having done these imports, we will specify that we are interested in working with a linear regression model. To do this, we let the Model class inherit from the LinearRegression class by writing
```python
class Model(LinearRegression):
```
To implement the `forward` method, we use the `predict` method inherited from the LinearRegression class.
```python
def forward(self, sample):
    return self.predict(sample)
```
Next we will implement the `save_model` method. For this, we will use `pickle.dump` from the pickle library to save a model as a binary file. 
```python
def save_model(self, save_path):
    opened_file = open(save_path, 'wb')
    pickle.dump(self, opened_file)
    opened_file.close()

    return True
```
For the `load_model` method, we will instead use `pickle.load` to load a pickled model again.
```python
def load_model(self, model_path):
    opened_file = open(model_path, 'rb')
    loaded_model = pickle.load(opened_file)
    opened_file.close()

    return loaded_model
```

### [[trainer.py]]
Next let's have a look at the Trainer class. This class lets us train and save a model based on training data. This model can then later be loaded to make predictions. As part of this class we will be reading and processing data from the dataset, which is stored in a .csv file. Therefore we will import the [pandas](https://pandas.pydata.org/) library which is useful for reading and processing data. So, start the file with
```python
from ml.model import Model
import pandas as pd
```
We first implement the `_load_train_data` method. Here we use the `pandas.read_csv` method, which reads a .csv file into a pandas DataFrame.
```python
def _load_train_data(self, dataset_path):
    train_dataset = pd.read_csv(dataset_path)
    return train_dataset
```
Next we look at the `_preprocess_train_data` method. Here we can preprocess the data in various ways, such as normalising or removing outliers or faulty data. In this simple case, we do not need to do any preprocessing of the data, so we simply return the train data.
```python
def _preprocess_train_data(self, train_data):
    return train_data
```
Now we can implement the main `train` method. First we read and preprocess the data using the methods we just implemented. Then we select the variables we wish to use to predict, which in this case is the square footage, condition, and age, given by the `sqft_living`, `condition`, and `yr_built` columns, and save it to the variable `X`, and also select the variable which we wish to predict, which in this case is the price given by the `price` column, and save it to the variable `y`. We then fit a model based on these variables and save it.
```python
def train(self, request):
    """
    Starts the training of a model based on data loaded by the self._load_train_data function
    """

    # Unpack request
    dataset_path = request.dataset_path
    save_path = request.save_path

    # Read the dataset from the dataset_path
    train_data = self._load_train_data(dataset_path)

    # Preprocess the dataset
    preprocessed_train_data = self._preprocess_train_data(train_data)

    # Train the model
    X = pd.DataFrame(preprocessed_train_data[[
                     'sqft_living', 'condition', 'yr_built']])
    y = pd.DataFrame(preprocessed_train_data['price'])
    self.model.fit(X, y)

    # Save the trained model
    return self.model.save_model(save_path)
```

### [[evaluator.py]]
The next class we will implement is the Evaluator class, which lets us evaluate a model which we have trained and saved. In order to evaluate a model, we will need to load test data, and for this we will again use the [pandas](https://pandas.pydata.org/) library. Furthermore, we need to use some evaluation metric to evaluate our models, and for this we use the mean absolute error. This is easily done by importing the `mean_absolute_error` from the [sklearn](https://scikit-learn.org/stable/) library. Hence we need the following imports at the beginning of the file.
```python
from ml.model import Model
import pandas as pd
from sklearn.metrics import mean_absolute_error
```
Next we implement the `_load_test_data` by using the pandas method `pd.read_csv`.
```python
def _load_test_data(self, dataset_path):
    test_dataset = pd.read_csv(dataset_path)
    return test_dataset
```
Since no preprocessing is done, we simply return the test data in the `_preprocess_test_data` method.
```python
def _preprocess_test_data(self, test_data):
    return test_data
```
With these methods implemented, we can now implement the `evaluate` method. We first load the model and save it so that we can retrieve it later. Then we load and preprocess the test data using the methods we implemented previously. Then we make predictions on the test dataset by passing the `sqft_living`, `condition`, and `yr_built` columns to the model, which returns the predicted prices for this data, and we find the actual values in the `price` column in the dataset. Then we compare the two using the `mean_absolute_error` method, and the result of this comparison is the score which we return.
```python
def evaluate(self, request):
    """
    Evaluates a trained model located at 'model_path' based on test data from the self._load_test_data function
    """

    # Unpack request
    dataset_path = request.dataset_path
    model_path = request.model_path

    # Loads a trained instance of the Model class
    # If no model has been trained yet proceed to follow the steps in ml.trainer.py
    self.model = Model()
    self.model = self.model.load_model(model_path)
    self.model_path = model_path

    # Read the dataset from the dataset_path
    test_data = self._load_test_data(dataset_path)

    # Preprocess dataset to prepare it for the evaluator
    test_dataset = self._preprocess_test_data(test_data)

    # Evaluate model
    predictions = self.model(
        test_dataset[['sqft_living', 'condition', 'yr_built']]
    )
    actual = test_dataset['price']

    score = mean_absolute_error(actual, predictions)

    return score
```

### [[predictor.py]]
Lastly we take a look at the Predictor class, which lets us make predictions from new data based on the model we have saved. Here we will use the [numpy](https://numpy.org/) library to transform the input sample which we want to predict from. To do this, we import numpy at the beginning of the file.
```python
from ml.model import Model
import numpy as np
```
Now we implement the `_preprocess` method, in which we transform the input data into a format which is accepted by the model. Since we need to input the square footage, condition, and year built, we take these three values and put them into a numpy array, which we can then give to the model.
```python
def _preprocess(self, sqft_living, condition, yr_built):
    array = np.zeros((1, 3), dtype=int)
    array[0][0] = sqft_living
    array[0][1] = condition
    array[0][2] = yr_built
    return array
```
For the `_postprocess` method, we add a dollar symbol to the front to clearly show that the price is given in dollars.
```
def _postprocess(self, prediction):
    return "$" + str(prediction[0][0])
```
Finally we implement the `predict` method, which first loads the model, then preprocesses the input sample and forwards it to the model in order to make a prediction.
```python
def predict(self, request):
    """
    Performs prediction on a sample using the model at the given path
    """

    # Unpack request
    sqft_living = request.sqft_living
    condition = request.condition
    yr_built = request.yr_built
    model_path = request.model_path

    # Loads a trained instance of the Model class
    # If no model has been trained yet proceed to follow the steps in ml.trainer.py
    self.model = Model()
    self.model = self.model.load_model(model_path)
    self.model_path = model_path

    # Preprocess the inputted sample to prepare it for the model
    preprocessed_sample = self._preprocess(sqft_living, condition, yr_built)

    # Forward the preprocessed sample into the model as defined in the __call__ function in the Model class
    prediction = self.model(preprocessed_sample)

    # Postprocess the prediction to prepare it for the client
    prediction = self._postprocess(prediction)

    return prediction
```

# FastAPI Docs 

The FastAPI documentation can be accessed by going to http://localhost:4242/docs. Here you will see a list of all the API endpoints that are defined. Click on one of the endpoints, then click “Try it out” followed by “Execute” to test that endpoint. 

# Testing the API

## Using Curl
Now that we have finished implementing all the details, it is time to test how it works through the API. In order to send requests to the API, we will make use of [curl](https://curl.se/).

In VS Code, open a terminal by clicking the Terminal button in the top toolbar and selecting New terminal. Then type `python api.py` into the terminal and press enter to start the webserver. You should get some output similar to the following.
```
INFO:     Started server process [268]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:4242 (Press CTRL+C to quit)
```
Now open another terminal and type `curl http://127.0.0.1:4242/api/health`. If you get the following output, the server is ready to be used.
```
{
    "uptime": "0:01:58.134678",
    "status": "UP",
    "port": "4242"
}
```

Now, it is important that we train a model and save it before trying to evaluate or predict, otherwise we will get errors. Execute the following command in a terminal: `curl --header "Content-Type: application/json" --request POST --data '{"dataset_path":"house-price-data/train_data.csv","save_path":"house-price-data/model.sav"}' http://127.0.0.1:4242/api/train`. You should receive the following output, indicating success.
```
{
    "result": true
}
```
You can also observe in VS Code that the data folder now contains a file called `model.sav`. Now that we have a trained model, we can evaluate its performance with a call to the evaluate endpoint by executing the following command: `curl --header "Content-Type: application/json" --request POST --data '{"dataset_path":"house-price-data/test_data.csv","model_path":"house-price-data/model.sav"}' http://127.0.0.1:4242/api/evaluate`. You should get the following output.
```
{
    "result": 172375.82537201577
}
```
This means that the mean absolute error of our model is about $172375.

Finally, let's try to make a prediction. If we have a house with 2000 square feet of living space in a condition with a rating of 3 and a build year of 1987, how much does the model predict that our house will be worth? To see this, type `curl --header "Content-Type: application/json" --request POST --data '{"sqft_living":"2000","condition":"3","yr_built":"1987","model_path":"house-price-data/model.sav"}' http://127.0.0.1:4242/api/predict` into a terminal. This should give you the following output
```
{
    "result": "$475692.4778796383"
}
```
This means that the model predicts that a house with the given features should have a value of around $475692.


You can now test that the API works as intended, using one of the methods described below. Before testing, make sure that you have started the API by running `python api.py` in a terminal inside the project in VS Code. 

## Using Postman

Finally you can use the graphical tool Postman to test the API. For each request, make sure you choose “Body” and then “raw” as the parameter type. 



# Improving the model

Here are some suggestions for things you can try modifying in order to improve the model. 

## Suggestion 1 

## Suggestion 2 

# Deployment 

# App 