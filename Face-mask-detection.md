This guide will show you how to implement and use a Face Mask Detector. The Face Mask Detector will be implemented using the Emily API framework build with the [Emily CLI](https://github.com/amboltio/emily-cli) (```emily build api <projectName>```). 

The demo code is available at [link](https://github.com/amboltio/emily-cli/tree/main/demos/face-mask-detector/face-mask-detector-api).

### What you will get
1. A Face Mask Detector implemented as an Emily API framework.
2. A simple client for testing the API (requires a device with webcam).  

<div align="center">
<img src="https://github.com/amboltio/emily-cli/blob/main/demos/face-mask-detector/face-mask-detector-client/static/imgs/face_mask_detector.png" alt="Face Mask Detector" width="400" height="500"/>
</div>

## Create Emily Project

Firstly, we can create an empty Emily API project using the Emily CLI. Open a terminal and navigate to the folder where the new project should be created. Now, write ```emily build api face-mask-detector``` to make an Emily API project called **face-mask-detector**. 

When prompted, select the **full emily image** (we will be using PyTorch for this project). When asked whether you want to mount data, select **yes**, and enter a path to an empty folder called **pretrained_models**, in which we will download a pre-trained Face mask classifier to later on. E.g. /user/name/pretrained_models. **Note:** you have to create this folder. 
Finally, agree to have VS Code and Docker automatically start.