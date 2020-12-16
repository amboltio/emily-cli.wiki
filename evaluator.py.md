Return to [[Machine learning API|machine-learning-api#python-scripts]].  
  
The Evaluator class lets you evaluate how well a trained model performs against some evaluation metric.
```python
from ml.model import Model


class Evaluator:
    """
    The Evaluator class is used for evaluating a trained model instance.
    In order to get started with evaluating a model the following steps needs to be taken:
    1. Train a model following the steps in ml.trainer.py
    2. Prepare test data on which the model should be evaluated on by implementing the _read_test_data() function and
    the _preprocess_test_data function
    """

    def __init__(self):
        self.model_path = ""
        self.model = None
```
The main part of the Evaluator class is the `evaluate` method, which takes as input the path to the test dataset and the path to a saved model made by the [[Trainer class|trainer.py]] to be evaluated. This method first loads the model from the model path, however it only loads the model if the model path provided is different from previous call in order to speed up the request handling.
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
        if model_path != self.model_path:
            self.model = Model()
            self.model.load_model(model_path)
            self.model_path = model_path
```
Next the test dataset is loaded by the `_load_test_data` method, which must be implemented. Then the test data is preprocessed by the `_preprocess_test_data` method. Note that in order for the evaluation to be meaningful, you must preprocess the test data in the same way as the training dataset was preprocessed in the [[Trainer class|trainer.py]]. Then you must implement how to evaluate the model based on the test data. The details of this depends on which evaluation metric you wish to use.
```python
        # Read the dataset from the dataset_path
        test_data = self._load_test_data(dataset_path)

        # Preprocess dataset to prepare it for the evaluator
        test_dataset = self._preprocess_test_data(test_data)

        # TODO 3: implement steps which evaluates the model here
        # e.g. model.eval() for sklearn models
        score = None

        return score
```
The `_load_test_data` and `_preprocess_test_data` methods are defined as:
```python
    def _load_test_data(self, dataset_path):
        """
        TODO 1: Implement steps for reading the dataset used for evaluation
        e.g. Reading data from a mounted drive 'data/test/' (pandas.read_csv()) or from a database
        """
        test_dataset = None
        return test_dataset

    def _preprocess_test_data(self, test_data):
        """
        TODO 2.: Implement preprocessing steps which prepares the dataset for evaluation
        e.g. normalizing the data, removing noisy data, splitting up the data into input values and target values
        """
        preprocessed_test_data = test_data
        return preprocessed_test_data
```
Lastly, the `__call__` method simply calls the evaluate method.
```python
    def __call__(self, request):
        return self.evaluate(request)
```
Go to the [[previous|trainer.py]] file or return to [[Machine learning API|machine-learning-api#python-scripts]].  