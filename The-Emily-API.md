This guide gives an overview of the parts that make up the Emily API.

In order to start using the Emily API, you must first [[create an Emily project|How to set up an Emily project]]. Open a terminal and navigate to the project folder created by Emily. For example, if you have created a project called test-project using `emily build api test-project` in the Documents folder, then type `cd ~/Documents/test-project`. Once you have navigated to the project folder, type `code .` to open the project in VS Code.

[[images/emily-api/emily-api1.png]]

You will see a box in the bottom-right corner saying
"Folder contains a Dev Container configuration file. Reopen folder to develop in a container."
Press the button "Reopen in Container". When this is done, you will see [Dev Container: test-project on Emily] in the status bar, indicating that the project now runs in the container created by Emily.

[[images/emily-api/emily-api2.png]]

# Structure of the Emily API
An Emily project consists of six different parts:

[[images/emily-overview.png]]

These six parts correspond to six different python scripts:
1. api.py: This file defines the endpoints which can be called in the Emily API. By default, the three main endpoints are train, evaluate, and predict, which call the corresponding classes. These are used, respectively, to train a model, evaluate a model, and use a model to predict. For more information, see [[api.py]].
2. emily.py: The Emily class is a wrapper class. When calls are made to the API, the API calls the Emily class, which in turn calls methods on the Evaluator, Predictor, or Trainer class, depending on what API call was made. You should not need to make any modifications to the Emily class. For more information, see [[emily.py]].
3. evaluator.py: The Evaluator class handles the evaluation of a trained model, i.e. assigning a score to a given model, indicating how well this model performs on test data. You will need to choose how you want to evaluate a model, and implement the chosen method in the Evaluator class. For more information, see [[evaluator.py]].
4. model.py: The Model class determines what kind of model is used in your Emily project. There are a myriad of models used in AI, such as neural networks, decision trees, support vector machines, and linear regression, to name a few. You must choose a model and make sure that the Model class inherits from the relevant model class. For more information, see [[model.py]].
5. predictor.py: The Predictor class uses the Model class to make predictions from new data. For more information, see [[predictor.py]].
6. trainer.py: The Trainer class trains a model from training data, and saves this model so that it can later be used for evaluation by the Evaluator class and for prediction by the Predictor class. For more information, see [[trainer.py]].