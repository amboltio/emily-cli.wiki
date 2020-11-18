This guide will show you how to implement a text recognition model in the Emily framework. Please note this demonstration is not supposed to provide an in-depth on text recognition, but rather show how to implement such solutions within the emily framework. The full code is available at the [github repository](https://github.com/amboltio/emily-cli/tree/main/demos/text-recognition) along with instructions on how the use/call the API.

## Content of this demo
- [Data](#data)
- [Create Emily project](#create-emily-project)
- [Emily API](#emily-api)
  * [emily.py](#emilypy)
  * [model.py](#modelpy)
  * [trainer.py](#trainerpy)
  * [evaluator.py](#evaluatorpy)
  * [predictor.py](#predictorpy)
- [Running API](#running-api)
- [Performing training, evaluation and prediction](#performing-training-evaluation-and-prediction)
  * [Training](#training)
  * [Evaluation](#evaluation)
  * [Prediction](#prediction)
- [Conclusion](#conclusion)

## Data
[Return to Table-of-Contents](#content-of-this-demo)  
The dataset for this demo is a single file named `intents_pizza_chatbot-danish.json`. This dataset contains a series of intents related to a pizza ordering chatbot. These intents contain the sentences (patterns) a pizza vendor is expected to say and their associated class (context). The patters are in Danish and an example is the pattern `hæng lige på` which is given the context `wait`. The data format is illustrated below:
```
{"intents": [
        {"tag": "order",
         "patterns": ["Hvad skulle det være", "hvad skal du have", "hvad skal du bruge", "hvad kan jeg gøre for dig"],
         "context": ["order"]
        },
        {"tag": "confirmation",
         "patterns": ["okay", "ja", "ok", "det er fint", "det kan du tro", "yes", "selvfølgelig", "jeps", "naturligvis", "det har jeg", "ja det kan vi godt", "sagtens"],
         "context": ["confirmation"]
        },
        ...
    ]
}
```
This dataset must be downloaded from the [github repository](https://github.com/amboltio/emily-cli/tree/main/demos/text-recognition) and placed in a folder you create, within the project, called `emily/data/`, as it is done in the repository.

## Create Emily project
[Return to Table-of-Contents](#content-of-this-demo)  
Now that the data has been made ready, an Emily project can be created. See [[How to set up an Emily project]] for details. Open a terminal and write `emily build api text-recognition` to make an Emily project called `text-recognition`. Select the full image, as [PyTorch](https://pytorch.org/) is needed for the deep learning model used to perform text recognition. Say no to GPU and CUDA support and when asked whether you want to mount data, select no.  

## Emily API
[Return to Table-of-Contents](#content-of-this-demo)  
Now that the Emily project is created and ready, let's go through each of the files in the Emily framework and see what needs to be changed. Select each file its review the changes.
- [model.py](model.py-for-Text-Recognition)
- [trainer.py](trainer.py-for-Text-Recognition)
- [evaluator.py](evaluator.py-for-Text-Recognition)
- [predictor.py](predictor.py-for-Text-Recognition)

## Running API
[Return to Table-of-Contents](#content-of-this-demo)  
Start the Text Recogition API by executing the following command **from the terminal in VSCode**:
```
python api.py
```

By default, when the API is running it will be accessible at http://127.0.0.1:4242.
To test the Text Recognition API, try running the following command **from a bash terminal**: 
```
curl http://127.0.0.1:4242/api/health
```
Alternatively the [Postman](https://www.postman.com/) tool can be used. Download and install this software, and then start it. You do not need to register a user in order to use it. Send a GET request to `http://127.0.0.1:4242/api/health`.
This should return:
```
{
  "host": "127.0.0.1",
  "port": 4242,
  "status": "UP",
  "threaded": true,
  "uptime": "0:40:09.718600"
}
```

## Performing training, evaluation and prediction
[Return to Table-of-Contents](#content-of-this-demo)  
The repository includes a pre-trained model, hence you can run evaluation or prediction without training a model first. However for continuity, how to send a training request will initially be explained followed by evaluation and lastly prediction.  
**Attention**: The very first time you start the server it may take a while to start. This is because it is downloading lools from the [NLTK toolkit](https://www.nltk.org/).  

### Training
[Return to Table-of-Contents](#content-of-this-demo)  
To make a training request to the api a POST request to `http://127.0.0.1:4242/api/train` must be made with the key/value pairs: `dataset_path=emily/data/intents_pizza_chatbot-danish.json` and `save_path=emily/model`. Such a request can be made by running the following command **from a bash terminal**: 
```
curl --location --request POST '127.0.0.1:4242/api/train?dataset_path=emily/data/intents_pizza_chatbot-danish.json&save_path=emily/model'
```
or using [Postman](https://www.postman.com/) sending a POST request to `127.0.0.1:4242/api/train` with the key/value pairs defined in the `Params` field.  

This should return:
```
{
  "success": true
}
```
when the model has finished training.  
You can change the data the model is trained on simply by creating a new `.json` file on the API side and and providing its path as the `dataset_path`. The model can also by saved at a different location by changing the value given to `save_path`. Remember to change `model_path` to the different location as well when performing evaluation and prediction.  
**Attention**: It might take some time if the model and dataset you are using a large as the server will only reply when it is done training.

### Evaluation
[Return to Table-of-Contents](#content-of-this-demo)  
To make an evaluation request to the api a POST request to `http://127.0.0.1:4242/api/evaluate` must be made with the key/value pairs: `dataset_path=emily/data/intents_pizza_chatbot-danish.json` and `model_path=emily/model`. Such a request can be made by running the following command **from a bash terminal**: 
```
curl --location --request POST '127.0.0.1:4242/api/evaluate?dataset_path=emily/data/intents_pizza_chatbot-danish.json&model_path=emily/model'
```
or using [Postman](https://www.postman.com/) sending a POST request to `127.0.0.1:4242/api/train` with the key/value pairs defined in the `Params` field.  

This should return:
```
{
  "result": {
    "acc": 1.0,
    "loss": 6.05328350502532e-05
  }
}
```

### Prediction
[Return to Table-of-Contents](#content-of-this-demo)  
To make an prediction request to the api a POST request to `http://127.0.0.1:4242/api/predict` must be made with the key/value pairs: `sample=<"some sample">` and `model_path=emily/model`.  
**Attention**: Replace `<"some sample">` with a sample of your choosing. It must be a string without `<>`. For example `sample="Er du der"`.
Such a request can be made by running the following command **from a bash terminal**: 
```
curl --location --request POST '127.0.0.1:4242/api/predict?sample=%22Er%20du%20der%22&model_path=emily/model'
```
**Note**: In the curl request the quotation marks are replaced the `UTF-8` encoding `%22` and spaces are replaced with `%20`.  
Alternativly the request can be made by using [Postman](https://www.postman.com/). Send a POST request to `127.0.0.1:4242/api/predict` with the key/value pairs defined in the `Params` field.  
**Note**: When using Postman the sample does not need to be manually encoded - simply write the sample in the value field. Remember to include quotation marks! 
This should return:
```
{
  "prediction": {
    "class": "prompt-for-presence",
    "prob": 0.9999352693557739
  }
}
```

## Conclusion
[Return to Table-of-Contents](#content-of-this-demo)  
You have now seen how the implement text recognition to predict the class/context of sentences in the Emily framework. You can now try to improve the model by expanding the network architecture defined in [model.py](#modelpy) or improving the preprocessing steps by for example counting the number of times a words is present in a sentence, instead of just checking whether or not it is present. You could also try to create your own dataset and see if you can make the computer understand the context of sentences related to a different topic.