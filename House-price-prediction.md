This guide will show you how to predict house prices via a simple linear regression model in the Emily framework. The full code is available at the [github repository](https://github.com/amboltio/emily-cli/tree/main/demos/house-price-prediction).

# Table of contents
* [Data](#data)
* [Create Emily project](#create-emily-project)
* [Emily API](#emily-api)
* [Testing the API](#testing-the-api)
* [Conclusion](#conclusion)

# Data
We will be working with the Boston housing dataset which can be downloaded [here](https://www.kaggle.com/altavish/boston-housing-dataset). For more info about the dataset, see [this page](https://www.cs.toronto.edu/~delve/data/boston/bostonDetail.html). The dataset contains 506 entries and 14 attributes for each entry. The attributes we will look at in this guide are `RM`, which denotes the number of rooms in a house, and `MEDV`, which denotes the median value of a house in $1000's. Download and extract this dataset into a folder called `data`.

For the purpose of this guide, we will need to split the data into two parts: a training dataset and a test dataset. To do this we will make a small python script which uses the [pandas](https://pandas.pydata.org/) library to read and save the dataset, and the [sklearn](https://scikit-learn.org/stable/) method `train_test_split` to do the splitting of the data. Make a file called `split.py` in the `data` folder where you saved the dataset, and write the following in that file.
```python
import pandas as pd
from sklearn.model_selection import train_test_split

data = pd.read_csv("HousingData.csv")

train, test = train_test_split(data, test_size=0.2)

train.to_csv(r'train_data.csv', index=False)
test.to_csv(r'test_data.csv', index=False)
```
Run the script in a terminal by typing `python split.py` or `python3 split.py`, depending on your python installation, and you should see two new files in your `data` folder called `train_data.csv` and `test_data.csv`.

# Create Emily project
Now that the data has been made ready, we can create the Emily project. See [[How to set up an Emily project]] for details. Open a terminal and write `emily build api house-price-prediction` to make an Emily project called `house-price-prediction`. Select the slim image, and say no to GPU and CUDA support. When asked whether you want to mount data, select yes, and enter the path to the `data` folder that you created in the previous step. For example, if the `data` folder was created in the `Documents` folder, type `/home/user/Documents/data` when prompted. Finally, agree to have VS Code and Docker automatically start.

# Emily API
Now that the Emily project is created and ready, let's go through each of the files in the Emily framework and see what needs to be changed.

## [[emily.py]]
No changes are needed in this file, so we can leave it as it is.

## [[model.py]]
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
For the `load_model` method, we will instead use `pickle.load` to load a pickled model again. This time we will also implement some error handling in case the model we are trying to load does not exist, which may happen if we forgot to first train and save the model.
```python
def load_model(self, model_path):
    opened_file = open(model_path, 'rb')
    loaded_model = pickle.load(opened_file)
    opened_file.close()

    return loaded_model
```

## [[trainer.py]]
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
Next we look at the `_preprocess_train_data` method. Here we can preprocess the data in various ways, such as normalising or removing outliers or faulty data. In this simple case, since we are only using one variable, we will simply remove entries that have missing values, since these may cause problems. Strictly speaking, this is not necessary, since if you have a look at the data, neither of the `RM` or `MEDV` attributes have missing values. However, if we want to add more variables later, we should be careful about missing values, so we remove them now. There are various ways to handle missing values, such as assigning the average or most common value. Here we remove them using the `dropna` method from pandas.
```python
def _preprocess_train_data(self, train_data):
    preprocessed_train_data = train_data.dropna()
    return preprocessed_train_data
```
Now we can implement the main `train` method. First we read and preprocess the data using the methods we just implemented. Then we select the variable we wish to use to predict, which in this case is the number of rooms given by the `RM` column, and save it to the variable `X`, and also select the variable which we wish to predict, which in this case is the median value given by the `MEDV` column, and save it to the variable `y`. We then fit a model based on these variables and save it.
```python
def train(self, request):
    """
    Starts the training of a model based on data loaded by the self._load_train_data function
    """

    # Unpack request
    dataset_path = request.args['dataset_path']
    save_path = request.args['save_path']

    # Read the dataset from the dataset_path
    train_data = self._load_train_data(dataset_path)

    # Preprocess the dataset
    preprocessed_train_data = self._preprocess_train_data(train_data)

    # Train the model
    X = pd.DataFrame(preprocessed_train_data['RM'])
    y = pd.DataFrame(preprocessed_train_data['MEDV'])
    self.model.fit(X, y)

    # Save the trained model
    return self.model.save_model(save_path)
```

## [[evaluator.py]]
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
In order to implement the `_preprocess_test_data` method, we simply replicate the steps we took to preprocess the training data. In this case, this means that we only remove missing values.
```python
def _preprocess_test_data(self, test_data):
    preprocessed_test_data = test_data.dropna()
    return preprocessed_test_data
```
With these methods implemented, we can now implement the `evaluate` method. We first load the model and save it so that we can retrieve it later. Then we load and preprocess the test data using the methods we implemented previously. Then we make predictions on the test dataset by passing the `RM` data to the model, which returns the predicted values for this data, and we find the actual values in the `MEDV` column in the dataset. Then we compare the two using the `mean_absolute_error` method, and the result of this comparison is the score which we return.
```python
def evaluate(self, request):
    """
    Evaluates a trained model located at 'model_path' based on test data from the self._load_test_data function
    """

    # Unpack request
    dataset_path = request.args['dataset_path']
    model_path = request.args['model_path']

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
    predictions = self.model(test_dataset['RM'].values.reshape(-1, 1))
    actual = test_dataset['MEDV']

    score = mean_absolute_error(actual, predictions)

    return score
```

## [[predictor.py]]
Lastly we take a look at the Predictor class, which lets us make predictions from new data based on the model we have saved. Here we will use the [numpy](https://numpy.org/) library to transform the input sample which we want to predict from. To do this, we import numpy at the beginning of the file.
```python
from ml.model import Model
import numpy as np
```
Now we implement the `_preprocess` method, in which we transform the input data, which is given as a simple number, into a format which is accepted by the model. Here we use the numpy library.
```python
def _preprocess(self, sample):
    return np.array(float(sample)).reshape(-1,1)
```
For the `_postprocess` method, since the `MEDV` variable is given in $1000's, we multiply the result by 1000 and add a dollar symbol to the front.
```
def _postprocess(self, prediction):
    return "$" + str(float(prediction) * 1000)
```
Finally we implement the `predict` method, which first loads the model, then preprocesses the input sample and forwards it to the model in order to make a prediction.
```python
def predict(self, request):
    """
    Performs prediction on a sample using the model at the given path
    """

    # Unpack request
    sample = request.args['sample']
    model_path = request.args['model_path']

    # Loads a trained instance of the Model class
    # If no model has been trained yet proceed to follow the steps in ml.trainer.py
    self.model = Model()
    self.model = self.model.load_model(model_path)
    self.model_path = model_path

    # Preprocess the inputted sample to prepare it for the model
    preprocessed_sample = self._preprocess(sample)

    # Forward the preprocessed sample into the model as defined in the __call__ function in the Model class
    prediction = self.model(preprocessed_sample)

    # Postprocess the prediction to prepare it for the client
    prediction = self._postprocess(prediction)

    return prediction
```

# Testing the API
Now that we have finished implementing all the details, it is time to test how it works through the API. In order to send requests to the API, we will make use the [Postman](https://www.postman.com/) tool. Download and install this software, and then start it. You do not need to register a user in order to use it.

In VS Code, open a terminal by clicking the Terminal button in the top toolbar and selecting New terminal. Then type `python api.py` into the terminal and press enter to start the webserver. Now go to the Postman tool and send a GET request to `http://0.0.0.0:4242/api/health`. If you get the following output, the server is ready to be used.
```
{
    "host": "*",
    "port": 4242,
    "status": "UP",
    "uptime": "0:00:18.809341"
}
```

Now, it is important that we train a model and save it before trying to evaluate or predict, otherwise we will get errors. In the Postman tool, make a POST request to `http://0.0.0.0:4242/api/train` where the key `dataset_path` has the value `data/train_data.csv` and the key `save_path` has the value `data/model.sav`. You should receive the following output, indicating success.
```
{
    "result": true
}
```
You can also observe in VS Code that the data folder now contains a file called `model.sav`. Now that we have a trained model, we can evaluate its performance with a call to the evaluate endpoint. In Postman, make a POST request to `http://0.0.0.0:4242/api/evaluate` where the key `dataset_path` has the value `data/test_data.csv` and the key `model_path` has the value `data/model.sav`. You should get the following output.
```
{
    "result": 4.0203266061645495
}
```
This means that the mean absolute error of our model is about $4000.

Finally, let's try to make a prediction. If we have a house with 6 rooms, how much does the model predict that our house will be worth? To see this, we make a POST request to `http://0.0.0.0:4242/api/train` where the key `sample` has value `6` and the key `model_path` has value `data/model.sav`. This should give you the following output
```
{
    "result": "$19588.8762740132"
}
```
This means that the model predicts that a house with 6 rooms should have a value of around $19500.

# Conclusion
You have now seen how to implement a simple linear regression model to predict house prices in the Emily framework. Of course, the simplicity of this model means that it also does not give great predictions. You can now try to improve the predictions of the model by including more variables in the model, by preprocessing the data more meaningfully, by training the model in a different way, or perhaps by trying a different kind of model.