# Overview 
This guide will show you how to build a sentiment analysis model for inferring the sentiment of movie reviews in the Emily framework. The full code is available at the [github repository](https://github.com/amboltio/emily-cli/tree/main/tutorials/sentiment-analysis).

If you just want to jump ahead and run this demo, a short tutorial for getting started is available here: [Sentiment Analysis](https://github.com/amboltio/emily-cli/tree/main/tutorials/sentiment-analysis).
<div align="center">
[[images/demos/sentiment-analysis/sentiment-analysis-client.png]]
</div>
We will use a model much simpler (and *significantly* faster) than a neural network, capable of analysing millions of reviews without breaking a sweat.

Specifically, the guide includes the following:
1. A simple sentiment analysis model built in Emily using
   - Naive Bayes
   - Text analysis
   - REST API
2. A simple HTML/JS/CSS client that consumes the API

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
The general goal of sentiment analysis is to attempt to infer the sentiment underlying a piece of text, a soundbite, a facial expression, etc. Generally, we are mostly concerned with whether the data displays *negative* or *positive* sentiment. In this demo, the sentiment analysis will be performed on pieces of text.

# Result

# Compatible Emily version 

This guide was made with Emily version 0.2.5

# Recommended theory

## Theory 1

## Theory 2

# Data 

## Get the data
We will be working with the IMDB Dataset of 50K Movie Reviews which can be downloaded [here](https://www.kaggle.com/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews). 

## Data overview
The data is presented as a CSV file of the following format: 
```
review          sentiment
-------------------------
<review text>   positive
<review text>   positive
<review text>   negative
<review text>   positive
<review text>   negative
<review text>   negative
```

## Data preparation
Make a directory for your project with a `data` subdirectory and download the dataset to that directory, e.g. to `~/dev/sentiment-analysis/data/dataset.csv`.

# Implementation 

The project is implemented using the Emily platform. 

## Create an Emily project
Now that the data has been made ready, we can create the Emily project. Open a terminal and write `emily build`. Name the project `sentiment-analysis-api`. Select the `Machine learning API - Machine learning template with API` template and the `Slim (For non-deep learning projects)` image. Finally select the `Visual Studio Code` editor to open the project and start editing it.

## Project setup
Now that the Emily project is created and ready, let's go through each of the files in the Emily framework and see what needs to be changed.

### [[api.py]]
In the `api.py` file, we train the model when the server starts up:
```python
if __name__ == '__main__':
    # Train the model when the API starts (training is skipped after the data has been written once)
    emily.trainer.train(request)
```

### [[emily.py]]
No changes are needed in this file, so we can leave it as it is.

### [[model.py]]
We will implement a naive Bayes classifier by hand. Naive Bayes classifiers are incredibly simple and powerful models of computation that leverage basic probability theory to classify data intelligently. *This makes them prime choices for analysing huge amounts of data without requiring significant resources.*

The classification is simple. The score for a review to be in class `c` where `c` is either `positive` or `negative`, is given by the chain-rule: 
```
score(review, c) = Product of P(w|c) * P(c) for w in vocabulary
```
where `P(w|c)` is either the occurrence or non-occurrence `P(!w|c)` of the word `w` in the review.

The probabilities `P(w|c)` and `P(c)` is what the model learns from the training data. 
The training algorithm is even simpler; it's just counting:
1. `P(word|positive)` is how often `word` occurs in a `positive` review divided by the number of `positive` reviews.
   - `P(!word|positive) = 1 - P(word|positive)`.
2. `P(positive)` is the number of reviews that are `positive` divided by the total number of reviews.

**Tricks of the trade**  
The chain-rule is theoretically sound, but taking the product of many probabilities will lead to very small numbers, leading to numerical instability in most computers.

This can upset your system and your users.
Switching to log space can re-introduce stability: 
```
log score(word, c) = log P(c) + Sum of log [P(w|c) / P(!w|c)] for w in word
```

We can speed the model up even further by pre-calculating the score of an "empty" review and only adjusting for the words in the review rather than the entire vocabulary: 
```
empty = score(nil, c) = Product of P(!w|c) * P(c) for w in the vocabulary
score(review, c) = empty * Product of [P(w|c) / P(!w|c)] * P(c) for w in the review  <-- Lightning fast
```

Let's implement the model. The `fit()` method trains the model and learns the probabilities, and `forward()` calculates the classification we just described: 

```python
from collections import defaultdict
import pickle
from tqdm import tqdm
import json
import numpy as np

class Model():

    def __init__(self):
        super().__init__()
        self.word_idx_map = {}

        # Probability of a word given a class
        self.p_w = {
            'positive': np.zeros(0),
            'negative': np.zeros(0)
        }

        # Probability of a class
        self.p = {
            'positive': 0,
            'negative': 0
        }

        # Score of the empty review given a class
        self.s_e = {
            'positive': 0,
            'negative': 0
        }

    def fit(self, review_sentiment_pairs):
        review_counts, word_counts = self._count_occurrences(review_sentiment_pairs)

        for c in ['positive', 'negative']:
            self.p[c] = review_counts[c] + sum(review_counts.values())
            self.p_w[c] = self._compute_conditional_probabilities(
                review_counts, word_counts, c
            )

        self.s_e['positive'] = self._empty_score('positive')
        self.s_e['negative'] = self._empty_score('negative')

    def forward(self, words):
        words = self._filter_words(words)
        positive_score = self._score(words, 'positive')
        negative_score = self._score(words, 'negative')
        return positive_score, negative_score

    def save_model(self, save_path):
        with open(save_path, 'wb') as fp:
            pickle.dump(self, fp)

    def load_model(self, model_path):
        with open(model_path, 'rb') as fp:
            model = pickle.load(fp)
            self.__dict__.update(model.__dict__)

    def _idx_vector(self, words):
        return [self.word_idx_map[word] for word in words]

    def _empty_score(self, c):
        return np.log(self.p[c]) + np.sum(np.log(1 - self.p_w[c]))

    def _score(self, words, c):
        i = self._idx_vector(words)

        return np.exp(self.s_e[c]) + np.exp(np.sum(np.log(
            self.p_w[c][i] / (1 - self.p_w[c][i]))
        ))

    def _filter_words(self, words):
        return set(words).intersection(set(self.word_idx_map.keys()))

    def _count_occurrences(self, review_sentiment_pairs):
        i = 0
        review_counts = {
            'positive': 0,
            'negative': 0
        }
        word_counts = {
            'positive': defaultdict(int),
            'negative': defaultdict(int)
        }
        for words, sentiment in tqdm(review_sentiment_pairs, '[Counting...]'):
            review_counts[sentiment] += 1
            for word in set(words):
                word_counts[sentiment][word] += 1
                if word not in self.word_idx_map:
                    self.word_idx_map[word] = i
                    i += 1

        return review_counts, word_counts

    def _compute_conditional_probabilities(self, review_counts, word_counts, c):
        vocab_size = len(self.word_idx_map)
        p_w = np.zeros(vocab_size)
        for word, n in tqdm(word_counts[c].items(), f'[Calculating {c} probabilities...]'):
            i = self.word_idx_map[word]
            p_w[i] = n / review_counts[c]

        return p_w

    def __call__(self, sample):
        return self.forward(sample)
```


### [[trainer.py]]
Inside the `ml/trainer.py` file, we need to load and preprocess the dataset to prepare it for training.

First, we will import Pandas in order to load the CSV file. Then, in the `_load_training_data()` method, we will load and return the row values: 
```python
import pandas as pd

...

class Trainer:
    ...
    def _load_train_data(self, dataset_path):
        with open(dataset_path) as fp:
            dataset = pd.read_csv(fp).values

        return dataset
``` 

**Preprocessing**  
Next, we will create a function for normalising text. We will import the Natural Language ToolKit package `nltk` for doing this. 

Text preprocessing is arduous work, and it's difficult to make efficient without writing ugly code.
The following is an example of such preprocessing, but you should look at your data and determine what kind of preprocessing you could benefit from.

Create the following functions: 
```python
import re
import nltk
from nltk.stem.porter import PorterStemmer

...

nltk.download('punkt')      # Load punctuation sets
nltk.download('stopwords')  # Load stopword sets

stopwords = set(nltk.corpus.stopwords.words('english'))
porter = PorterStemmer()
clause_punctuation_regex = re.compile(r"^[.:;!?]$")
negating_word_regex = re.compile(r"(?:^(?:never|no|nothing|nowhere|noone|none|not|havent|hasnt|hadnt|cant|"
                                 r"couldnt|shouldnt|wont|wouldnt|dont|doesnt|didnt|isnt|arent|aint)$)|n't")

def _negate(words):
    negated = []
    is_negated = False

    for word in words:
        if clause_punctuation_regex.match(word):
            if is_negated:
                is_negated = False
            continue

        elif negating_word_regex.match(word):
            is_negated = True

        negated.append(f'{word}{"_NEG" if is_negated else ""}')
    return negated

def _normalize_words(words):
    normalized = []
    for word in words:
        if word in stopwords:
            continue
        normalized.append(porter.stem(word))

    return normalized

def normalize_text(text):
    text = text.lower()
    words = nltk.word_tokenize(text)
    words = _negate(words)
    words = _normalize_words(words)
    return words
```

The `normalize_text()` function takes in a string of text, and processes the string as follows: 
- Converts the string to lowercase
- Converts the string into a list of tokens/words, e.g. `'this hasn't been tokenized' --> ['this', 'has', "n't", 'been', 'tokenized']`
- Negates words by appending `_NEG` to them if they follow a negating word (e.g., `not`, `never`) until a clause-ending punctuation mark is found
- Removes any punctuation characters, as these do not carry sentiment on their own
- Removes stopwords, i.e., filler words that add no useful information (e.g., `and`, `that`, `so`, ...)
- Reduces every word to its *stem* or its *root word*, e.g. `[stemming, reduces, the, potential, difference, between, semantically, equivalent, sentences] --> [stem, reduc, the, potenti, differ, between, semant, equival, sentenc]` 

Call this function in the `_preprocess_train_data()` method:
```python
from tqdm import tqdm  # Wraps iterables and prints a progress bar

...

class Trainer:
    ...
    def _preprocess_train_data(self, train_data, preprocess_data_path):
        ...
        preprocessed = []
        for review, sentiment in tqdm(train_data, '[Preprocessing training data...]'):
            preprocessed.append((normalize_text(review), sentiment))
        
        return preprocessed
```

Preprocessing this relatively small dataset will take a long time. Let's make sure to save it so we don't have to do it every time we start the server: 

```python
import os
import pickle

...

class Trainer:
    ...
    def _preprocess_train_data(self, train_data, preprocess_data_path):
        # Check if we already have a preprocessed dataset, load it if we do
        if preprocess_data_path and os.path.isfile(preprocess_data_path):
            with open(preprocess_data_path, 'rb') as fp:
                return pickle.load(fp)
        
        ... (run the preprocessing)

        # Write the preprocessed data to the file
        if preprocess_data_path:
            with open(preprocess_data_path, 'wb') as fp:
                pickle.dump(preprocessed, fp)
 
        return preprocessed
```

With that, we just have to provide a path (we can just put the preprocessed data in the same directory as the training data) for the preprocessing data to `_preprocess_train_data()`:
```python
class Trainer:

    ...

    def train(self, request):
        # Unpack request
        dataset_path = './data/dataset.csv'
        save_path = './data/nb.pickle'

        # Read the dataset from the dataset_path
        train_data = self._load_train_data(dataset_path)

        # Preprocess the dataset
        preprocessed_train_data = self._preprocess_train_data(
            train_data, './data/preprocessed.pickle')
        ...
```

Lastly, add the call to `model.fit()` inside the `train()` method: 
```python
class Trainer:
    ...
    train(self, request): 
        ...
        # Fit the model
        self.model.fit(preprocessed_train_data)

        # Save the trained model
        self.model.save_model(save_path)

        return True
```

### [[evaluator.py]]
Is left as is since it is unused.

### [[predictor.py]]
We change the unpacking of the request slightly so that it always saves to the same file.

```python
def predict(self, request):
    # Unpack request
    sample = request.args['sample']
    model_path = './data/nb.pickle'
```

Other than that, the only changes we need to make to this file is in the `_preprocess()` and `_postprocess()` methods:
```python
from ml.trainer import normalize_text
...
class Predictor:
    ...
    def _preprocess(self, sample):
        return normalize_text(sample)

    def _postprocess(self, prediction):
        positive_score, negative_score = prediction
        return {
            'positive': positive_score,
            'negative': negative_score
        }
```

# FastAPI Docs 

The FastAPI documentation can be accessed by going to http://localhost:4242/docs. Here you will see a list of all the API endpoints that are defined. Click on one of the endpoints, then click “Try it out” followed by “Execute” to test that endpoint. 

# Testing the API

## Using Curl
Now that we have finished implementing all the details, it is time to test how it works through the API. In order to send requests to the API, we will make use of [curl](https://curl.se/).

In VS Code, open a terminal by clicking the Terminal button in the top toolbar and selecting New terminal. Then type `python api.py` into the terminal and press enter. The API will launch and start preprocessing the data. After preprocessing is done and the model is fitted, the webserver will be started. You should get some output similar to the following.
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

Try curling the API to test it: 
```
curl -X POST http://localhost:4242/api/predict?sample=The+movie+was+great+and+I+loved+it+!
```

You should see the following result: 
```
{"result":{"negative":0.043361251614724365,"positive":0.1955567123235549}}
```

## Using Postman

Finally you can use the graphical tool Postman to test the API. For each request, make sure you choose “Body” and then “raw” as the parameter type. 

# Improving the model

Here are some suggestions for things you can try modifying in order to improve the model. 

## Suggestion 1 

## Suggestion 2 

# Deployment 

# App 
While implementing a web-client is out of scope for this guide, you can get the code [here](https://github.com/amboltio/emily-cli/tree/main/tutorials/sentiment-analysis). To use the client, start the API in your Emily project by running `python api.py` in the VS Code terminal. Once the API is running, you should be able to use the client by opening the `index.html` in your browser.

For the interested, `scripts/script.js` contains the code that consumes the Emily API: 
```javascript
...
const getPrediction = async (text) => {
    const response = await fetch(`${apiBaseUrl}/api/predict`, { method: 'POST', body: JSON.stringify({"sample": text})})
    const body = await response.json()
    return body.result
}
```