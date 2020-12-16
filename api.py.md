Return to [[Machine learning API|machine-learning-api#python-scripts]].  
  
The `api.py` file is responsible for defining the API endpoints and what happens when they are accessed.

The first part of the file is setup. Importing the required libraries, initializing the Emily class and configuring the API.  
```python
from flask import request, jsonify
import json
from utilities import get_uptime, configure_app
from ml.emily import Emily
from waitress import serve

emily = Emily()

# --- Welcome to your Emily API! --- #

# See the README for guides on how to test it.

# Your API endpoints under http://yourdomain/api/...
# are accessible from any origin by default.
# Make sure to restrict access below to origins you
# trust before deploying your API to production.

config_file = 'config.json'
config = json.load(open(config_file))

app = configure_app(config['project_name'], cors={
    r'/api/*': {
        "origins": "*"
    }
})
```
The first endpoints then defined which are standard endpoints showing information about the API, such as name, uptime, and status(also outlined in the [[API guide|API]]).
```python
@app.route('/api/health')
def healthcheck():
    return jsonify({
        'uptime': get_uptime(),
        'status': 'UP',
        'host': config['connection']['host'],
        'port': config['connection']['port'],
    })


@app.route('/api')
def hello():
    return f'The {config["project_name"]} API is running (uptime: {get_uptime()})'
```
The three machine learning endpoints are then defined.  
The first of which is is the train endpoint, which allows you to train and save a model, as implemented in the [[Trainer class|trainer.py]]. This model can then subsequently be used to make predictions. This endpoint is a POST request, which takes as arguments a `dataset_path`, which is the path to the training dataset, and a `save_path`, which is the path to where you want the trained model to be saved.
```python
@app.route('/api/train', methods=['POST'])
def train():
    """
    Expected request fields:
    dataset_path
    save_path
    """
    return jsonify({
        'result': emily.train(request)
    })
```
The second machine learning endpoint is the evaluate endpoint, which allows you to evaluate how well a model performs. The exact metric (such as classification accuracy, mean absolute error, etc.) by which the model is evaluated is determined by the implementation of the [[Evaluator class|evaluator.py]]. This endpoint is a POST request, which takes as arguments a `dataset_path`, which is the path to the test data, and a `model_path`, which is the path to the saved model that is to be evaluated.
```python
@app.route('/api/evaluate', methods=['POST'])
def evaluate():
    """
    Expected request fields:
    dataset_path
    model_path
    """
    return jsonify({
        'result': emily.evaluate(request)
    })
```
The third machine learning endpoint is the predict endpoint, which allows you to send data to the API and have it use a model to make predictions based on the data, as implemented in the [[Predictor class|predictor.py]]. This endpoint is a POST request, which takes as arguments a `sample`, which is the data from which to make a prediction, and a `model_path`, which is the path to the saved model that will make the prediction.
```python
@app.route('/api/predict', methods=['POST'])
def predict():
    """
    Expected request fields:
    sample
    model_path
    """
    return jsonify({
        'result': emily.predict(request)
    })
```

Lastly a waitress server is started to serve the API. Waitress implements a python Web Server Gateway Interface(WSGI) server.
```python
if __name__ == '__main__':
    serve(app, listen=f'{config["connection"]["host"]}:{config["connection"]["port"]}')
```
[[Next|emily.py]] we will go through `emily.py`.  
You can also [[return|machine-learning-api#python-scripts]] to Machine learning API.