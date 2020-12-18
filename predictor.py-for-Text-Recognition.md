Return to [text recognition](Text-recognition#emily-api) demo.  
See original template for this file at [[emily.py]].  
Review changes to [previous](evaluator.py-for-Text-Recognition) file.  

In this file additional libraries must be imported. These are the same as for evaluation but also includes [`numpy`](https://numpy.org/) for data manipulation. These are added in the beginning of the file, following the import of the `Model` class, as such:
```python
import numpy as np
import pickle
import os

# Natural language toolkit (used for stemming and tokenization)
import nltk
nltk.download('punkt', quiet=True)
nltk.download('wordnet', quiet=True)
from nltk.stem.snowball import DanishStemmer

# PyTorch used for deep learning
import torch
from torch.nn.functional import softmax
```

The `__init__` function is the same as used for evaluation. Before defining `predict` - `_preprocess` and `_postprocess` will be defined. `_preprocess` takes the input sentence and encodes it into the _"bag of words"_ format and returns it. If no words from the sentence are present in the vocabulary `_preprocess` will return `None`. This is because if no words are present in the vocabulary, the model will not be able to make a valid prediction.  
```python
def _preprocess(self, sample):
    # tokenize and stem the pattern
    sentence_words = nltk.word_tokenize(sample, language='danish')
    sentence_words = [self.ds.stem(word) for word in sentence_words]
    # convert to "bag of words" - matrix of N words, vocabulary matrix
    bow = [0] * len(self.vocab)
    for s in sentence_words:
        for i, w in enumerate(self.vocab):
            if w == s:
                # assign 1 if current word is in the vocabulary position
                bow[i] = 1
    bow = np.array(bow)
    # return None if the sum of bow is 0 size, that means none of the words
    # in the input sentence is present in our vocabulary hence no valid
    # prediction can made. Otherwise return the bow in tensor form.
    if sum(bow) == 0:
        return None
    else:
        return torch.Tensor(bow)
```

`_postprocess` takes the prediction made by the model, performs softmax and determines the class with the highest probability. This class along with its probability is then returned.
```python
def _postprocess(self, prediction):
    # perform softmax to get class probabilities
    prediction = softmax(prediction, dim=0)

    # determine class with the highest probability
    class_prob, class_idx = torch.max(prediction, 0)

    # retrive the class name by index
    predicted_class = self.classes[class_idx.item()]

    return {"class": predicted_class, "prob": class_prob.item()}
```

The last function before `predict` is `__call__` which remains unchanged.

The `predict` function is provided one additional arguments `load_method` which by default is set to `state dict`. `predict` then performs the same model path check as in `evaluate`. It then calls `_preprocess` to prepare the sample for the model. The sample is then passed through the model and its class and probability is determined using `_postprocess`. Finally the result is returned.
```python
def predict(self, request, load_method='state dict'):

    sample = request.args['sample']
    model_path = request.args['model_path']

    # (Re)load model if the given model path differs from the pervious model path
    if model_path != self.model_path:
        self.model = Model()
        self.model.load_model(model_path, load_method)
        self.model.eval()

        # load configuration data
        self.vocab = pickle.load(open(os.path.join(model_path, 'vocab.pkl'), 'rb'))
        self.classes = pickle.load(open(os.path.join(model_path, 'classes.pkl'), 'rb'))

        self.model_path = model_path

    # Preprocess the inputted sample to prepare it for the model
    preprocessed_sample = self._preprocess(sample)
    if preprocessed_sample is None:
        return None

    # Forward the preprocessed sample into the model as defined in the __call__ function in the Model class
    prediction = self.model(preprocessed_sample)
    if prediction is None:
        return None

    # Postprocess the prediction to prepare it for the client
    postprocessed_prediction = self._postprocess(prediction)
    return postprocessed_prediction
```
[Next](Text-recognition#testing-api) how the API is used will be shown.