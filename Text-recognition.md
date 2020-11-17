This guide will show you how to implement a text recognition model in the Emily framework. The full code is available at the [github repository](https://github.com/amboltio/emily-cli/tree/main/demos/text-recognition).

## Data
The dataset for this demo is a single file named `intents_pizza_chatbot-danish.json`. This dataset contains a series intents related to a pizza ordering chatbot. These intents contains the sentences(patterns) a pizza vendor is expected to say and their associated class(context). The patters are in danish and an example is the pattern `hæng lige på` which is given the context `wait`. The data format is illustrated below:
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
## Create Emily project
Now that the data has been made ready, an Emily project can be created. See [[How to set up an Emily project]] for details. Open a terminal and write `emily build api test-recognition` to make an Emily project called `text-recognition`. Select the full image as [PyTorch](https://pytorch.org/) is needed for the deep learning model used to preform text recognition. Say no to GPU and CUDA support and when asked whether you want to mount data, select no.  

## Emily API
Now that the Emily project is created and ready, let's go through each of the files in the Emily framework and see what needs to be changed.

### [[emily.py]]
No changes are needed in this file, so leave it as it is.

### [[model.py]]
In this file additional libraries must be imported. Firstly [`os`](https://docs.python.org/3/library/os.html) to join paths and files names, [`json`](https://docs.python.org/3/library/json.html) to save and load meta data about a trained model, [`matplotlib`](https://matplotlib.org/) to create and save a graph of the training process, and [`torch`](https://pytorch.org/) to perform deep learning. This added in the beginning of the file as such:
```python
import os
import json
import matplotlib.pyplot as plt
import torch
from torch import nn
```

The `Model` class is then set to inhered from the `torch.nn.Module` as such:
```python
class Model(nn.Module):
```

The `__init__` function is left as is however another function called `define_network_layer` is added to the `Model` class. This function will define the layers from which the model architecture is created. In cases where the input and output size of the network is known these layers can be defined in the `__init__` function instead. The `define_network_layer` function is defined after `__init__` as such:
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

The `save_model` function is changed to be able to save a trained model as both a `state dict` and a `check point`. Having saved the model as a `check points` enables easy continuation of model training at a later time. Lastly meta data about the training is also saved as this is needed to load the model again since the input and output size must be known. This is done as shown:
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

The `load_model` function is changed to enable the loading of models with different input and output sizes. Furthermore it is able to load a model as either a `state dict` or a `check point`. This is done by first loading the meta data(in which the input and output size of the network is defined). This information is then used to define the network layers and lastly depending on the loading method chosen the model is wither loaded from a `state dict` or a `checkpoint`. The implementation is shown below:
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

An additional function is added to the file named `save_training_diagram`. This function will take the training history of the model accuracy and loss and plot it on an image which is saved after training along with the model. This function is defined as shown:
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