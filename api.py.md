The `api.py` file is responsible for defining the API endpoints and what happens when they are accessed.

The first part of the file is setup.

```
from flask import Flask, request, jsonify
import json
from utilities import get_uptime, configure_app
from model.emily import Emily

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
The first endpoint defined is the predict endpoint, which allows you to send data to the API and have it use a model to make predictions based on the data, as implemented in the [Predictor class](). This endpoint is a POST request, which takes as arguments a `sample`, which is the data from which to make a prediction, and a `model_path`, which is the path to the saved model that will make the prediction. The endpoint returns the prediction that the model makes.
```
@app.route('/api/predict', methods=['POST'])
def predict():
    sample = request.args['sample']
    model_path = request.args['model_path']

    return jsonify({
        'prediction': emily.predict(sample, model_path)
    })
```
The second endpoint is the train endpoint, which allows you to train and save a model, as implemented in the [Trainer class](). This model can then subsequently be used to make predictions. This endpoint is a POST request, which takes as arguments a `dataset_path`, which is the path to the training dataset, and a `save_path`, which is the path to where you want the trained model to be saved. The endpoint returns a boolean: True if the model was successfully trained and saved, False if this did not succeed.
```
@app.route('/api/train', methods=['POST'])
def train():

    dataset_path = request.args['dataset_path']
    save_path = request.args['save_path']

    return jsonify({
        'success': emily.train(dataset_path, save_path)
    })
```
The third endpoint is the evaluate endpoint, which allows you to evaluate how well a model performs. The exact metric (such as classification accuracy, mean absolute error, etc.) by which the model is evaluated is determined by the implementation of the [Evaluator class](). This endpoint is a POST request, which takes as arguments a `dataset_path`, which is the path to the test data, and a `model_path`, which is the path to the saved model that is to be evaluated. The endpoint returns a score for how well the model performed under the evaluation metric.
```
@app.route('/api/evaluate', methods=['POST'])
def evaluate():

    dataset_path = request.args['dataset_path']
    model_path = request.args['model_path']

    return jsonify({
        'result': emily.evaluate(dataset_path, model_path)
    })
```
The remaining endpoints are standard endpoints showing information about the api, such as name, uptime, and status.
```
@app.route('/api')
def hello():
    return f'The {config["project_name"]} API is running (uptime: {get_uptime()})'


@app.route('/api/health')
def healthcheck():
    return jsonify({
        'uptime': get_uptime(),
        'status': 'UP',
        'host': config['connection']['host'],
        'port': config['connection']['port'],
        'threaded': config['connection']['threaded']
    })

if __name__ == '__main__':
    app.run(
        debug=True,
        host=config['connection']['host'],
        port=config['connection']['port'],
        threaded=config['connection']['threaded']
    )
```