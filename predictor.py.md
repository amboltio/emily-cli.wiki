Return to [[Machine learning API|machine-learning-api#python-scripts]].  
  
The Predictor class is responsible for making predictions from a model given new input data.
```python
from ml.model import Model


class Predictor:
    """
    The Predictor class is used for making predictions using a trained model instance based on the Model class
    defined in ml.model.py and the training steps defined in ml.trainer.py
    """

    def __init__(self):
        self.model_path = ""
        self.model = None
```
The main part of the Predictor class is the `predict` method, which takes as input the POST request from the API call. This request should contain a sample as well as the path to a model saved by the [[Trainer class|trainer.py]]. This method first unpacks the arguments from the request and then loads the model from the model path, it only loads the model if the model path provided is different from previous call in order to speed up the request handling.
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
        if model_path != self.model_path:
            self.model = Model()
            self.model.load_model(model_path)
            self.model_path = model_path
```
Afterwards, the sample data is preprocessed as specified in the `_preprocess` method. Since the kind of preprocessing needed for a project depends on the nature of the data and model involved in the project, the `_preprocess` method is left for you to implement. In order to have meaningful predictions, it is important that you make the same preprocessing for the sample data as you did for the training data in the [[Trainer class|trainer.py]].
```python
        # Preprocess the inputted sample to prepare it for the model
        preprocessed_sample = self._preprocess(sample)
```
After the preprocessing, the sample is forwarded into the model in order to make a prediction, as defined in the [[Model class|model.py]]. This prediction is then optionally postprocessed by the `_postprocess` method in order to make it compatible with the client requesting the prediction.
```python
        # Forward the preprocessed sample into the model as defined in the __call__ function in the Model class
        prediction = self.model(preprocessed_sample)

        # Postprocess the prediction to prepare it for the client
        prediction = self._postprocess(prediction)

        return prediction
```
The `_preprocess` and `_postprocess` methods are then defined.
```python
    def _preprocess(self, sample):
        """
        TODO 1: Implement preprocessing steps which prepares the inputted sample for the model
        e.g. normalizing the sample, remove noisy data from the sample, transforming/formatting the sample etc.
        Remove or ignore this function if no preprocessing steps are necessary
        """
        return sample

    def _postprocess(self, prediction):
        """
        TODO 2: Implement postprocessing steps which prepares the prediction for the client
        e.g. removing unnecessary decimal numbers from the prediction, transforming/formatting the prediction etc.
        Remove or ignore this function if no postprocessing steps are necessary
        """
        return prediction
```
Lastly the `__call__` method is simply defined to call the predict method with the provided request.
```python
    def __call__(self, request):
        return self.predict(request)
```

[[Next|trainer.py]] we will go through `trainer.py` or you can return to the [[previous|model.py]] file.  
You can also [[return|machine-learning-api#python-scripts]] to Machine learning API.
