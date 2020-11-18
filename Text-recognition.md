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
- [emily.py](emily.py-for-Text-Recognition)
- [model.py](model.py-for-Text-Recognition)
- [trainer.py](trainer.py-for-Text-Recognition)
- [evaluator.py](evaluator.py-for-Text-Recognition)
- [predictor.py](predictor.py-for-Text-Recognition)

### [[emily.py]]  
No changes are needed in this file, so leave it as it is.

### [[model.py]]  
In this file additional libraries must be imported. These are: [`os`](https://docs.python.org/3/library/os.html) to join paths and files names, [`json`](https://docs.python.org/3/library/json.html) to save and load meta data about a trained model, [`matplotlib`](https://matplotlib.org/) to create and save a graph of the training process, and [`torch`](https://pytorch.org/) to perform deep learning. These are added in the beginning of the file as such:
```python
import os
import json
import matplotlib.pyplot as plt
import torch
from torch import nn
```

The `Model` class is then set to inherit from the `torch.nn.Module` as such:
```python
class Model(nn.Module):
```

The `__init__` function is left as is, however another function called `define_network_layer` is added to the `Model` class. This function will define the layers from which the model architecture is created. In cases where the input and output size of the network is known these layers can be defined in the `__init__` function instead. The `define_network_layer` function is defined after `__init__` as such:
```python
def define_network_layers(self, input_size, output_size):
    self.fc1 = nn.Linear(input_size, 128)
    self.fc2 = nn.Linear(128, 64)
    self.fc3 = nn.Linear(64, output_size)
    self.dl = nn.Dropout(p=0.5)
    self.relu = nn.ReLU()
```

The `forward` function is changed to define the desired network architecture:
```python
def forward(self, x):
    x = self.dl(self.relu(self.fc1(x)))
    x = self.dl(self.relu(self.fc2(x)))
    x = self.fc3(x)
    return x
```

The `save_model` function is changed to be able to save a trained model as both a `state dict` and a `checkpoint`. Having saved the model as a `checkpoint` enables easy continuation of model training at a later time. Lastly meta data about the training is also saved as this is needed to load the model again, because the input and output size must be known. This is done as shown:
```python
def save_model(self, save_path: str, meta_data: dict, optimizer):
    model_state_dict_name = 'model_state_dict.pt'
    model_checkpoint_name = 'model_checkpoint.pt'

    # saves model state dict
    torch.save(self.state_dict(), os.path.join(save_path, model_state_dict_name))

    # saves model checkpoint
    torch.save({'epoch': meta_data['epoch'],
		'model_state_dict': self.state_dict(),
		'optimizer_state_dict': optimizer.state_dict(),
		'loss': meta_data['loss'],
		}, os.path.join(save_path, model_checkpoint_name))

    # save meta data
    with open(os.path.join(save_path, 'meta.json'), 'w') as fp:
        json.dump(meta_data, fp, indent=4)
	return True
```

The `load_model` function is changed to enable the loading of models with different input and output sizes. Furthermore it is able to load a model as either a `state dict` or a `checkpoint`. This is done by first loading the meta data (in which the input and output size of the network is defined). This information is then used to define the network layers and lastly depending on the loading method chosen the model is either loaded from a `state dict` or a `checkpoint`. The implementation is shown below:
```python
def load_model(self, model_path, load_method=None):
    if load_method is None:
        print('No load method selected. Defaulting to loading from state dict.')
        load_method = 'state dict'
    with open(os.path.join(model_path, 'meta.json'), 'r') as fp:
        meta_data = json.load(fp)
    self.define_network_layers(meta_data['input_size'], meta_data['output_size'])
        if load_method == 'state dict':
            return self.load_state_dict(torch.load(os.path.join(model_path, 'model_state_dict.pt')))
        elif load_method == 'checkpoint':
            checkpoint = torch.load(os.path.join(model_path, 'model_checkpoint.pt'))
            return self.load_state_dict(checkpoint['model_state_dict'])
```

An additional function is added to the file, named `save_training_diagram`. This function will take the training history of the model accuracy and loss, and plot it on an image which is saved after training, along with the model. This function is defined as below:
```python
def save_training_diagram(self, save_path, acc_history, loss_history):
    fig, axes = plt.subplots(nrows=1, ncols=2, figsize=(10, 6))
    # plot acc history
    axes[0].plot(acc_history, 'r')
    axes[0].set_title('model accuracy')
    axes[0].set_ylabel('accuracy')
    axes[0].set_xlabel('epoch')
    # plot loss history
    axes[1].plot(loss_history, 'b')
    axes[1].set_title('model loss')
    axes[1].set_ylabel('loss')
    axes[1].set_xlabel('epoch')
    # save figure
    fig.savefig(os.path.join(save_path, 'train.jpg'), transparent=False)
```

Lastly, the `__call__` function is left as is.

### [[trainer.py]]   
In this file additional libraries must be imported. These are: [`random`](https://docs.python.org/3/library/random.html) to randomly shuffle the data, [`json`](https://docs.python.org/3/library/json.html) to save and load meta data about a trained model, [`pickle`](https://docs.python.org/3/library/pickle.html) to save the dataset vocabulary and classes, [`os`](https://docs.python.org/3/library/os.html) to join paths and files names, [`nltk`](https://www.nltk.org/) for stemming and tokenization, and [`torch`](https://pytorch.org/) to perform deep learning. These are added in the beginning of the file, following the import of the `Model` class, as such:
```python
import random
import json
import pickle
import os

# Natural language toolkit (used for stemming and tokenization)
import nltk
nltk.download('punkt', quiet=True)
nltk.download('wordnet', quiet=True)
from nltk.stem.snowball import DanishStemmer

# PyTorch used for deep learning
import torch
from torch.optim import SGD
from torch.nn import CrossEntropyLoss
from torch.utils.data import TensorDataset, DataLoader
```

In the `__init__` function the danish stemmer is constructed from the `DanishStemmer` class of the  [`nltk`](https://www.nltk.org/) library, as shown:
```python
def __init__(self):
    self.ds = DanishStemmer()
    self.model = Model()
```

Before defining the `train` function all other functions in the class will be defined as these will be utillized by `train`. The first function is `_load_train_data`. This function simply opens the `.json` file at the provided path and loads it as a `dict`:
```python
def _load_train_data(self, dataset_path):
    # open data file
    data_file = open(dataset_path, encoding='utf-8').read()
    # load it as a dictionary from the json file
    train_dataset = json.loads(data_file)
    return train_dataset
```
This is followed by the `_preprocess_train_data` function. This function is changed to call two new functions `_define_vocab_classes_documents` and `_create_dataloader`. It also takes an additional argument `save_path` as it has to save the determined classes and vocabulary of the dataset for later use. It returns the defined `dataloader` along with the needed input and output size of the network. 
```python
def _preprocess_train_data(self, train_data, save_path):
    # determine the classes, documents a.k.a. patterns and the vocabulary of the dataset
    classes, documents, vocab = self._define_vocab_classes_documents(train_data, save_path)
    # create a dataloader and determine needed network input and output size
    dataloader, input_size, output_size = self._create_dataloader(classes, documents, vocab)
    return dataloader, input_size, output_size
```

The `_define_vocab_classes_documents` function loops through all the intents in the provided data file. It then determines the `classes`, words (stored in the `vocab`) and `documents` in the file. The 
`classes` and `vocab` are saved for later use and all three are returned. 
```python
def _define_vocab_classes_documents(self, train_data, save_path):
    intents = train_data
    vocab = []
    classes = []
    documents = []
    ignore_words = ['?', '!']

    for intent in intents['intents']:
        for pattern in intent['patterns']:
            # take each word and tokenize it
            w = nltk.word_tokenize(pattern, language='danish')
            vocab.extend(w)
            # adding documents
            documents.append((w, intent['tag']))
             # adding classes to the class list
            if intent['tag'] not in classes:
                classes.append(intent['tag'])

    # filter words to ignore
    vocab = [self.ds.stem(w) for w in vocab if w not in ignore_words]

    # determine the set of unique words and classes
    vocab = sorted(list(set(vocab)))
    classes = sorted(list(set(classes)))

    # store vocabulary and class names
    pickle.dump(vocab, open(os.path.join(save_path, 'vocab.pkl'), 'wb'))
    pickle.dump(classes, open(os.path.join(save_path, 'classes.pkl'), 'wb'))

    return classes, documents, vocab
```

The `_create_dataloader` function takes the `documents` and separates them into a list of patterns and a list of the classes associated to each pattern. Furthermore each pattern is encoded into _"bag of words"_ form, which create a matrix representation of the vocabulary with 1 for the words from the vocabulary, which exist in the pattern, and 0 for words that do not. Lastly the list of patterns and list of classes are randomly shuffled, converted to tensors, and used to create a `dataloader`.
```python
def _create_dataloader(self, classes, documents, vocab):
    inputs = []
    labels = []
    output_empty = [0] * len(classes)
    for doc in documents:
        # initializing bag of words
        bag = []
        # list of tokenized words for the pattern
        pattern_words = doc[0]
        # lemmatize each word - create base word, in attempt to represent related words
        pattern_words = [self.ds.stem(word) for word in pattern_words]
        # create our bag of words array with 1, if word match found in current pattern
        for w in vocab:
            bag.append(1) if w in pattern_words else bag.append(0)

        # output is a '0' for each tag and '1' for current tag (for each pattern)
        output_row = list(output_empty)
        output_row[classes.index(doc[1])] = 1

        inputs.append(bag)
        labels.append(output_row)
 
    # shuffle features
    data = list(zip(inputs, labels))
    random.shuffle(data)
    inputs, labels = zip(*data)

    # convert to PyTorch tensor of appropriate type
    inputs = torch.Tensor(inputs)
    labels = torch.Tensor(labels)

    # determine output and input size
    input_size = len(inputs[0])
    output_size = len(labels[0])

    # create data generator
    training_set = TensorDataset(inputs, labels)
    return DataLoader(training_set, self.batch_size), input_size, output_size
```

The last function before `train` is `__call__` which remains unchanged.

The `train` function is provided two additional arguments `batch_size` and `epoch` which by default are set to `4` and `200`, respectively. The function then creates the path to which the model will be saved (if it does not already exist). It then calls the `_load_train_data` followed by the `_preprocess_train_data`. When these have been called the data is prepared for training. The model is setup by defining the network layers based on the needed input and output size. Lastly the optimizer and criterion is defined and the training is ready to commence. For each epoch, batches are retrieved from the `dataloader`. The batches are forwarded through the network and based on the models prediction, the loss can be calculated. This loss is then backpropagated. 
For each epoch the accuracy of the model is calculated and stored. Finally after the training, the meta data is defined, and the training graph and model are saved. See below:
```python
def train(self, dataset_path: str, save_path: str, batch_size=4, epochs=200):
    self.batch_size = batch_size
    self.epochs = epochs

    # create the model save directory if it does not already exist
    if not os.path.exists(save_path):
        os.makedirs(save_path)

    # Read the dataset from the dataset_path
    train_data = self._load_train_data(dataset_path)

    # Preprocess the dataset
    data_loader, input_size, output_size = self._preprocess_train_data(train_data, save_path)
    
    # Define network
    self.model.define_network_layers(input_size, output_size)

    # Compile model. Stochastic gradient descent with Nesterov accelerated gradient
    self.model.train()
    optimizer = SGD(self.model.parameters(), lr=0.01, weight_decay=1e-5, momentum=0.9, nesterov=True)
    criterion = CrossEntropyLoss()

    loss_history = []
    acc_history = []

    # Fitting and saving the model
    for epoch in range(epochs):
    epoch_loss = 0
    epoch_acc = 0
        for batch in data_loader:
            inputs, labels = batch
            # zero the parameter gradients
            # to prevent gradient accumulation
            optimizer.zero_grad()

            # perform forward pass
            outputs = self.model(inputs)

            # cross entropy loss expects the target as a single
            # number between 0 and number of classes which is determined as:
            target = torch.max(labels, 1)[1]

            # calculate loss
            loss = criterion(outputs, target)

            # determine parameter gradients
            loss.backward()

            # update parameters based on gradients
            optimizer.step()

            # calculate accuracy
            # this accuracy is simply the percentage of predictions
            # with the correct class having the highest activation
            pred_idxs = torch.argmax(outputs, dim=1)
            label_idxs = torch.argmax(labels, dim=1)
            acc = (pred_idxs == label_idxs).float().sum() / len(inputs)

            # accumulate loss and acc for the epoch
            epoch_loss += loss
            epoch_acc += acc

        # calculate epoch loss and acc and append it to the training history
        epoch_loss = epoch_loss / len(data_loader)
        epoch_acc = epoch_acc / len(data_loader)
        loss_history.append(epoch_loss)
        acc_history.append(epoch_acc)

    # Define meta data used to save as 'checkpoint'
    meta_data = {'epoch': epoch + 1,
                 'loss': float(epoch_loss),
                 'acc': float(epoch_acc),
                 'input_size': input_size,
                 'output_size': output_size,
                 'optimizer': str(optimizer).splitlines(),
                 'model': str(self.model).splitlines()}

    # Save training diagram
    self.model.save_training_diagram(save_path, acc_history, loss_history)

    # Save and return the trained model
    return self.model.save_model(save_path, meta_data, optimizer)
```
### [[evaluator.py]]  
In this file additional libraries must be imported. These are: [`pickle`](https://docs.python.org/3/library/pickle.html) to save the dataset vocabulary and classes, [`json`](https://docs.python.org/3/library/json.html) to save and load meta data about a trained model, [`os`](https://docs.python.org/3/library/os.html) to join paths and files names, [`nltk`](https://www.nltk.org/) for stemming and tokenization, and [`torch`](https://pytorch.org/) to perform deep learning. These are added in the beginning of the file, following the import of the `Model` class, as such:
```python
import pickle
import json
import os

# Natural language toolkit (used for stemming and tokenization)
import nltk
nltk.download('punkt', quiet=True)
nltk.download('wordnet', quiet=True)
from nltk.stem.snowball import DanishStemmer

# PyTorch used for deep learning
import torch
from torch.nn import CrossEntropyLoss
from torch.utils.data import TensorDataset, DataLoader
```

In the `__init__` function gradient calculation is disabled and the danish stemmer is constructed from the `DanishStemmer` class of the  [`nltk`](https://www.nltk.org/) library, as shown:
```python
def __init__(self):
    # Disabling gradient calculation to reduce memory consumption for computations
    torch.no_grad()

    self.model_path = ""

    # initialize stemmer
    self.ds = DanishStemmer()
```

As with `trainer`, before defining the `evaluate` function all other functions in the class will be defined as these will be utilized by `evaluate`. The first function is `_load_train_data`. This function simply opens the `.json` file at the provided path and loads it as a `dict`:
```python
def _load_test_data(self, dataset_path):
    # open data file
    data_file = open(dataset_path, encoding='utf-8').read()
    # load it as a dictionary from the json file
    test_dataset = json.loads(data_file)
    return test_dataset
```

This is followed by the `_preprocess_test_data` function. This function is changed to call two new functions `_define_documents` and `_create_dataloader`. It returns the defined `dataloader`. This is done as shown:
```python
def _preprocess_test_data(self, test_data):
    # determine the documents a.k.a. patterns in the dataset
    documents = self._define_documents(test_data)
    # create a dataloader
    dataloader = self._create_dataloader(documents)
    return dataloader
```
The `_define_documents` function loops through all the intents in the provided data file and extracts the `documents`:
```python
def _define_documents(self, test_data):
    intents = test_data
    documents = []

    for intent in intents['intents']:
        for pattern in intent['patterns']:
            # take each word and tokenize it
            w = nltk.word_tokenize(pattern, language='danish')
            # adding documents
            documents.append((w, intent['tag']))

    return documents
```

The `_create_dataloader` works similarly to the one in the training:
```python
def _create_dataloader(self, documents):
    inputs = []
    labels = []
    output_empty = [0] * len(self.classes)
    for doc in documents:
        # initializing bag of words
        bag = []
        # list of tokenized words for the pattern
        pattern_words = doc[0]
        # lemmatize each word - create base word, in attempt to represent related words
        pattern_words = [self.ds.stem(word) for word in pattern_words]
        # create our bag of words array with 1, if word match found in current pattern
        for w in self.vocab:
            bag.append(1) if w in pattern_words else bag.append(0)

        # output is a '0' for each tag and '1' for current tag (for each pattern)
        output_row = list(output_empty)
        output_row[self.classes.index(doc[1])] = 1

        inputs.append(bag)
        labels.append(output_row)

    # convert to PyTorch tensor of appropriate type
    inputs = torch.Tensor(inputs)
    labels = torch.Tensor(labels)

    # create data generator
    test_set = TensorDataset(inputs, labels)

    return DataLoader(test_set, self.batch_size)
```

The last function before `evaluate` is `__call__` which remains unchanged.

The `evaluate` function is provided two additional arguments `batch_size` and `load_method` which by default are set to `4` and `state dict`, respectively. Initially the function determines if the `model_path` has changed from the last class, if so it updates the model to the one at the provided path. The test data is then loaded using `_load_test_data` and a `dataloader` is constructed using `_preprocess_test_data`. The evaluation criterion is set and the function loops over the entire dataset - batch by batch. It determines the loss and accuracy of the model, for each batch. After the loop is complete, it determines the overall loss and accuracy of the model, on the given test dataset, which it then returns. See below:
```python
def evaluate(self, dataset_path: str, model_path: str, batch_size=4, load_method='state dict'):
    # (Re)load model if the given model path differes from the privous model path
    if model_path != self.model_path:
        self.model = Model()
        self.model.load_model(model_path, load_method)
        self.model.eval()

        # load configuration data
        self.vocab = pickle.load(open(os.path.join(model_path, 'vocab.pkl'), 'rb'))
        self.classes = pickle.load(open(os.path.join(model_path, 'classes.pkl'), 'rb'))

        self.model_path = model_path

    self.batch_size = batch_size

    # Read the dataset from the dataset_path
    test_data = self._load_test_data(dataset_path)

    # Preprocess dataset to prepare it for the evaluator
    data_loader = self._preprocess_test_data(test_data)

    # Fitting and saving the model
    criterion = CrossEntropyLoss()
    loss = 0
    acc = 0
    for batch in data_loader:
        inputs, labels = batch

        # perform forward pass
        outputs = self.model(inputs)

        # cross entropy loss expectes the target as a single
        # number between 0 and #classses which is determined as:
        target = torch.max(labels, 1)[1]

        # calculate loss
        loss += criterion(outputs, target)

        # calculate accuracy
        # this accuracy is simply the percentage of predictions
        # with the correct class having the highest activation
        pred_idxs = torch.argmax(outputs, dim=1)
        label_idxs = torch.argmax(labels, dim=1)
        acc += (pred_idxs == label_idxs).float().sum() / len(inputs)

    loss = loss / len(data_loader)
    acc = acc / len(data_loader)

    return {"loss": float(loss), "acc": float(acc)}
```
### [[predictor.py]]  
In this file additional libraries must be imported. These are the same as for evaluation but also includes [`numpy`](https://numpy.org/) for data manipulation. These are added in the beginning of the file, following the import of the `Model` class, as such:
```python
import numpy as np
import pickle
import json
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
def predict(self, sample: str, model_path: str, load_method='state dict'):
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