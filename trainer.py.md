Return to [[Machine learning API|machine-learning-api#python-scripts]].  
  
The Trainer class allows you to train an instance of the [[Model class|model.py]] on a given training dataset.
```python
from ml.model import Model

class Trainer:
    """
    The Trainer class is used for training a model instance based on the Model class found in ml.model.py.
    In order to get started with training a model the following steps needs to be taken:
    1. Define the Model class in ml.model.py
    2. Prepare train data on which the model should be trained with by implementing the _read_train_data() function and
    the _preprocess_train_data() function
    """

    def __init__(self):
        self.model = Model()  # creates an instance of the Model class (see guidelines in ml.model.py)
```
The main part of the Trainer class is the `train` method, which takes as input the POST request from the API call. By default, this will contain a path to the training dataset and another path to where the trained model will be saved. First these paths are unpacked from the request, and then the training dataset is read through the `_load_train_data` method, which you must implement the details of. 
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
```
After this, the training data is preprocessed in the `_preprocess_train_data` method, which you must implement to get the desired preprocessing for the provided data. Finally, the part which trains the model must be implemented, after which the trained model is saved and returned by the method.
```python
        # Preprocess the dataset
        preprocessed_train_data = self._preprocess_train_data(train_data)

        # TODO 3: implement steps which trains a model using the preprocessed_train_data
        # e.g. model.fit() for sklearn models

        # Save the trained model
        return self.model.save_model(save_path)
```
The `_load_train_data` and `_preprocess_train_data` methods are then defined.
```python
    def _load_train_data(self, dataset_path):
        """
        TODO 1: Implement steps for reading the dataset used for training
        e.g. Reading data from a mounted drive 'data/train/' (pandas.read_csv()) or from a database
        """
        train_dataset = None
        return train_dataset

    def _preprocess_train_data(self, train_data):
        """
        TODO 2.: Implement preprocessing steps which prepares the dataset for training
        e.g. normalizing the data, removing noisy data, splitting up the data into input values and target values
        """
        preprocessed_train_data = train_data
        return preprocessed_train_data
```
Lastly the `__call__` method is simply defined to call the train method with the provided request.
```python
    def __call__(self, request):
        return self.train(request)
```


[[Next|evaluator.py]] we will go through `evaluator.py` or you can return to the [[previous|predictor.py]] file.  
You can also [[return|machine-learning-api#python-scripts]] to Machine learning API.
