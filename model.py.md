The Model class specifies which kind of model will be used in your Emily project. To do this, make the Model class inherit from a specific type of model implementation, such as `class Model(LinearRegression)` for a linear regression model.

Since most of its functionality comes from the inherited model implementation, the Model class itself does not have many methods.
```
class Model():
    """
    The Model class defines the Machine Learning model which should be used for training/evaluation/prediction
    TODO 1: Specify an appropriate Machine Learning model which the Model class should extend from
    ------
    E.g. 'class Model(sklearn.linear_model.LinearRegression)' or 'class Model(torch.nn.Module)'
    """

    def __init__(self):
        super().__init__()  # Inherit methods from the super class which this class extends from
```
Since most of its functionality comes from the inherited model implementation, the Model class itself does not have many methods. However, there are some methods which you must implement. The first is the `forward`-method, which forwards the given sample into the model, in order to make predictions. Since the details of how this is done depends on the chosen model implementation, you will have to fill in the details of this method.
```
    def forward(self, sample):
        """
        TODO 2:Implement the steps which forwards the inputted sample into the model
        e.g. super().__call__(), self.predict(), self.predict_proba etc.
        The implementation depends on the Machine Learning model this Model class extends
        """
        return sample
```
In addition you must specify how the model is stored and loaded, since the details of this also depends on the chosen model implementation. Popular ways of saving and loading models include [Pickle](https://docs.python.org/3/library/pickle.html) and [Joblib](https://joblib.readthedocs.io/en/latest/).
```
    def save_model(self, save_path):
        """
        TODO 3: Implement steps for saving the model instance.
        e.g. using the pickle module (pickle.dump(model)) for sklearn models or torch.save(model) for PyTorch models
        save_path : str
            The path where a trained model should be saved to
        :return: True if the model is successfully save else False
        """
        successfully_saved = False
        return successfully_saved

    def load_model(self, model_path):
        """
        TODO 4: Implement steps for loading a trained model
        e.g. using the pickle module (pickle.load(model)) for sklearn models or torch.load for PyTorch models'
        model_path : str
            The path where the trained model is located and should be loaded from
        :return: A trained model
        """
        loaded_model = self
        return loaded_model

    def __call__(self, sample):
        return self.forward(sample)
```