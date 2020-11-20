This guide will show you how to implement a face mask detector. The face mask detector will be implemented using the [Emily API](https://github.com/amboltio/emily-cli/wiki/The-Emily-API), build with the [Emily platform](https://github.com/amboltio/emily-cli) and it's (```emily build api <projectName>```) command. 

If you just want to jump ahead and run this demo, a short tutorial for getting started is available here: [Face Mask Detector](https://github.com/amboltio/emily-cli/tree/main/demos/face-mask-detector/face-mask-detector-api).

If you want to learn more about how a face mask detector can be implemented in detail, continue reading.

# What you will end up with
1. A [Face Mask Detector](https://github.com/amboltio/emily-cli/tree/main/demos/face-mask-detector/face-mask-detector-api) implemented in the Emily API.
2. A [simple client](https://github.com/amboltio/emily-cli/tree/main/demos/face-mask-detector/face-mask-detector-client) for testing the API (requires a device with webcam).  

<div align="center">
<img src="https://github.com/amboltio/emily-cli/blob/main/demos/face-mask-detector/face-mask-detector-client/static/imgs/face_mask_detector.png" alt="Face Mask Detector" width="400" height="500"/>
</div>

# Table of contents
1. [Creating an Emily API Project](https://github.com/amboltio/emily-cli/wiki/Face-mask-detection#creating-an-emily-api-project)
2. [Importing a Face Detector (OpenCV)](https://github.com/amboltio/emily-cli/wiki/Face-mask-detection#importing-a-face-detector-opencv)
3. [Implementing a Face Mask Detector in the Emily API](https://github.com/amboltio/emily-cli/wiki/Face-mask-detection#Implementing-a-face-mask-detector-in-the-emily-api)
    * [api.py](https://github.com/amboltio/emily-cli/wiki/Face-mask-detection#apipy)
    * [model.py](https://github.com/amboltio/emily-cli/wiki/Face-mask-detection#modelpy)
    * [predictor.py](https://github.com/amboltio/emily-cli/wiki/Face-mask-detection#predictorpy)

# Creating an Emily API Project

Firstly, we create an empty [Emily API](https://github.com/amboltio/emily-cli/wiki/The-Emily-API) project using the Emily CLI. Open a terminal and navigate to a folder where the new project should be created in. Now, write ```emily build api face-mask-detector``` in the terminal, to make an [Emily API](https://github.com/amboltio/emily-cli/wiki/The-Emily-API) project called **face-mask-detector**. 

When prompted, select the **full emily image** (we will be using PyTorch for this project). When asked whether you want to mount a local data drive, select **No**. Finally, agree to have VS Code and Docker automatically start.

# Importing a Face Detector (OpenCV)

The first step of being able to detect whether a person is wearing a face mask or not is to find the face in the input image. 
For that purpose, a simple face detector class has been created which can be found and downloaded from here: [face_detector.py](https://github.com/amboltio/emily-cli/blob/main/demos/face-mask-detector/face-mask-detector-api/ml/face_detector.py).

The face detector class inside the face_detector.py file is implemented using the very popular Python computer vision library [OpenCV](https://opencv.org/).
Move face_detector.py into the ml-folder inside the face-mask-detector project. 

The ml-folder inside the project should now look the following:
```
ml/
  - __init__.py
  - emily.py
  - evaluator.py
  - face_detector.py
  - model.py
  - predictor.py
  - trainer.py
```

# Implementing a Face Mask Detector in the Emily API

Now that the Emily API is created and the pre-made face detector is imported, let's go through each of the files in the empty Emily API and see what needs to be added, in order to implement a face mask detector. We will make addition to the following files:

* api.py 
* ml/model.py
* ml/predictor.py

The [[emily.py]], [[trainer.py]] and [[evaluator.py]] files should simply be left as they are for this demo. 

## [[api.py]]

The api.py file is where the endpoints of our REST API are defined. We will make changes to the /api/predict endpoint defined inside 
the predict method (``def predict()``).  

```
@app.route('/api/predict', methods=['POST'])
def predict():

    sample = request.form['sample']
    model_path = os.path.join(os.getcwd(), "data/custom_model.pt")

    return jsonify({
        'prediction': emily.predict(sample, model_path)
    })
```

There are two things to note here. First, the 'sample' is read from a request form. The 'sample' is assumed to be a base 64 encoding of an image. A demo client which shows how exactly to send the POST requests can be found here: [face mask detector client](https://github.com/amboltio/emily-cli/tree/main/demos/face-mask-detector/face-mask-detector-client).
Secondly, we need to create a directory inside the face-mask-predictor project directory in which a pre-trained face mask classifier model should be placed, called 'custom_model.pt'.

**Important:** Make sure to download the pre-trained model named 'custom_model.pt' and place in under face-mask-detector/data/custom_model.pt. Download the pre-trained model here: [download pre-trained model](https://github.com/amboltio/emily-cli/tree/main/demos/face-mask-detector/face-mask-detector-api/data).

## [[model.py]]
Inside the [[model.py]] file, we will define and implement a face mask classifier model, which given an image, will make a prediction whether the image is containing a face wearing a face mask or not. The face mask classifier will be implemented using, [PyTorch](https://pytorch.org/), a deep learning library for Python. 

### Import libraries
First we will import PyTorch and some of it's sub-modules at the top of our **model.py** file and make our **Model** class inherit from PyTorch's neural network module (```torch.nn.Module```). The torch.nn.Module is the base class for all neural network modules in PyTorch.

```
import torch                            # This will import PyTorch
from torch import nn                    # This will import PyTorch's Neural Network module
from torch.nn import functional as F    # This will import PyTorch's convolution function module 

class Model(torch.nn.Module):           # The Model inherits methods and properties from the torch.nn.Module
    ...
```

### The **\_\_init\_\_ method**
In the Model class' constructor (```def __init__(self)```) we will define the layers of the face mask classifier.

```
class Model(torch.nn.Module):

    def __init__(self):
        super().__init__()  # Inherit methods from the super class which this class extends from
        self.conv1 = torch.nn.Conv2d(in_channels=3, out_channels=32, kernel_size=3, stride=1)    
        self.conv2 = torch.nn.Conv2d(32, 64, 3, 1)
        self.conv3 = torch.nn.Conv2d(64, 128, 3, 1)
        self.conv4 = torch.nn.Conv2d(128, 128, 3, 1)
        self.dropout1 = torch.nn.Dropout(0.25)
        self.dropout2 = torch.nn.Dropout(0.5)
        self.fc1 = torch.nn.Linear(4608, 128)
        self.fc2 = torch.nn.Linear(128, 2)
    
    ...
```

The face mask classifier will be a small Convolutional Neural Network (CNN), consisting of 4 convolutional layers, 2 dropout layers and 2 fully connected layers. ```self.conv1 = torch.nn.Conv2d(3, 32, 3, 1)``` defines a convolutional layer which has 3 input channels, 32 output channels, a kernel size of 3 and a stride of 1. For more info checkout the documentation for [torch.nn.Conv2d](https://pytorch.org/docs/stable/generated/torch.nn.Conv2d.html).

### The **forward method**

Now we will define the forward method (```def forward(self, sample):```) of the Model class. The forward method takes an image as input and passes it forward into the neural network layers. The forward method is called in the Predictor class' predict method. But we will get back to that later. 

```
class Model(torch.nn.Module):
    
    ...
    
    def forward(self, sample):
        # First layer
        x = self.conv1(sample)
        x = F.relu(x)
        x = F.max_pool2d(x, 2)

        # Second layer
        x = self.conv2(x)
        x = F.relu(x)
        x = F.max_pool2d(x, 2)

        # Third layer
        x = self.conv3(x)
        x = F.relu(x)
        x = F.max_pool2d(x, 2)

        # Fourth layer
        x = self.dropout1(x)
        x = self.conv4(x)
        x = F.relu(x)
        x = F.max_pool2d(x, 2)

        # Fifth layer
        x = torch.flatten(x, 1)
        x = self.fc1(x)
        x = F.relu(x)
        x = self.dropout2(x)

        # Final layer
        x = self.dropout2(x)
        x = self.fc2(x)
        output = F.log_softmax(x, dim=1)
        return output
    
    ...
```

What the forward method will do, is take a sample (an image) as input and output two probabilities, one for whether the face in the input image is wearing a facemask and one for whether the face is not wearing a facemask. The fully connected layer (```self.fc2(x)```) outputs two numbers, which are then converted to probabilities by the softmax layer (```F.log_softmax(x, dim=1)```).

### the **\_\_call\_\_ method**
The ```__call__``` method in the Model class calls the forward method. The ```__call__``` method is a [built-in Python function](https://docs.python.org/3/library/functions.html), which makes the Model class a 'callable'. This simply means we will be able to write things like:

```
model = Model()
model(sample)    # This will pass the sample into the __call__ method
```

### The **load_model method**

The load_model method will load a trained face mask classifier located at a path defined by model_path. The load_model method is called from inside the Predictor class in **predictor.py**, before making a prediction.

The load_model method should look the following:
```
class Model(torch.nn.Module):
    
    ...

    def load_model(self, model_path):
        """
        Steps for loading a trained model
        model_path : str
            The path where the trained model is located and should be loaded from
        """
        self.load_state_dict(torch.load(model_path))
    ...

```

### The **save_model method**
We will leave this method as it is. The method is only used when training a new model, from within the Trainer class in **trainer.py**.

## [[predictor.py]]

Inside the predictor.py file we find the Predictor class, which is used for making predictions using a trained model instance based on the Model class which we have just defined in the [[model.py]] file. 

### Import libraries
First we will import the libraries which we are going to need for implementing the Predictor class. By default, the Model class is imported. 
The following libraries should be imported:

```
from ml.model import Model
from ml.face_detector import FaceDetector    # Import the pre-made face detector

import torch                                 # Import PyTorch
import base64                                # Import library for encoding/decoding base64 strings. The input image is a base64 string

import numpy as np

from torchvision import transforms
from PIL import Image
from io import BytesIO
```

### The **\_\_init\_\_ method**

In the Predictor's constructor method (```def \_\_init\_\_```) we will initiate the pre-made Face Detector class from face_detector.py.

```
class Predictor:

    def __init__(self):
        self.model_path = ""
        self.model = None
        self.face_detector = FaceDetector()
    
    ...
```

### The **predict** method

The **predict** method is the main method of the Predictor class. The predict method will do four things:
    1. Load a pre-trained face mask classifier model given the a path to a model (model_path)
    2. Pre-process the inputted sample (in our case a base 64 encoded image)
    3. Forward the preprocessed sample into the loaded model
    4. Post-process the sample to prepare it for the client

```
class Predictor:
    ...

    def predict(self, sample, model_path):
        # Loads a trained instance of the Model class
        # If no model has been trained yet proceed to follow the steps in model.trainer.py
        if model_path != self.model_path:
            self.model = Model()
            self.model.load_model(model_path)
            self.model_path = model_path
        else:
            self.model = self.model

        # Preprocess the inputted sample to prepare it for the model
        preprocessed_sample = self._preprocess(sample)

        # Forward the preprocessed sample into the model as defined in the __call__ function in the Model class
        if preprocessed_sample is None:
            prediction = None
            return prediction
           
         # Forward input into the model
        torch.no_grad()    # Disable gradient calculations which are only necessary during training.
        prediction = self.model(preprocessed_sample)

        # Postprocess the prediction to prepare it for the client
        prediction = self._postprocess(prediction)

        return prediction
    ...
```
### The **\_preprocess** method

The purpose of the preprocessing method is to prepare the inputted image sample for the model. 
We convert the 64 bit encoded image into a Pillow (PIL) Image and makes sure to only use the
3 color channels (some webcameras might have additional channels e.g. an alpha channel). 

Then we pass the image into the face detector. 

Finally, the image is transformed by resizing it to a height of 128 and a width of 128 and 
converting it into a tensor (This is necessary as our face mask classifier model is a PyTorch model,
and PyTorch models requires tensor objects as input).

```
class Predictor:
    ...

    def _preprocess(self, sample):
        """
        Steps which prepares the inputted sample for the model
        """
        # Convert the base64 encoded input image into a PIL Image
        self._image = Image.open(BytesIO(base64.b64decode(sample)))
        self._image = np.asarray(self._image)
        self._image = self._image[:,:,:3]

        # Extract the face from the image
        self._face = self.face_detector.detect_face(self._image)
        if self._face is None:
            return None
        face, eyes = self._face
        (x1, y1, x2, y2) = face
        self._face_image = self._image[y1:y2, x1:x2].copy()
        self._face_image = Image.fromarray(self._image)

        # Define transformation functions and compose into a single PyTorch transformation function
        transform_fns = transforms.Compose([
            transforms.Resize((128, 128)),
            transforms.ToTensor()
        ])

        # Transform image into a PyTorch Tensor
        tensor = transform_fns(self._face_image)

        # Append an extra dimension to the image (128, 128, 3) -> (1, 128, 128, 3)
        tensor = tensor.unsqueeze(0)

        # Prepare the sample for the CPU or GPU
        tensor = tensor.to(device="cpu")
        return tensor
    ...
```

### The **\_postprocess** method

The purpose of the **\_postprocess** method is to prepare the output of the face mask classifier model for the client.
The output of the model is two probabilities; one probability for whether a person in the image is wearing a face mask and one probability for whether the person is not. 

The only thing which is left to do, is check which of the probabilities are greatest and return that one and to convert the outputted probability from being a PyTorch tensor to a float. the **\_postprocess** method then looks the following:

```
class Predictor:
    ...
    def _postprocess(self, prediction):
        """
        Steps which prepares the prediction for the client
        """
        _, prediction = prediction.max(1)
        prediction = prediction.detach().cpu().numpy()[0]
        return prediction
    ...
```

## Conclusion

We have now successfully implemented a face mask detector into the Emily API.
The only thing left is to start the Face Mask Detector API by executing the following command from the terminal in VSCode:

```
python api.py
```

To test the Face Mask Detector, a simple client has been implemented which makes use of your web camera and sends POST requests to the Face Mask Detector API. Check out the [Face Mask Detector client](https://github.com/amboltio/emily-cli/tree/main/demos/face-mask-detector/face-mask-detector-client)


