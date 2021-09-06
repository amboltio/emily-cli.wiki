After Emily has been [[installed|Install Emily]] along with its [[requirements|Install Emily requirements]], you can start to use it.  

1. **Start by running `emily` in the terminal.**  
This will provide you with a welcome message as seen below.  
[[images/install-windows/windows-installer-v1.1.0/emily-welcome.PNG]]  
You can also run `emily --help` to get more information about the `emily` command along with its sub-commands.  
Furthermore you can get more information for any sub-command by running `emily <sub-command> --help`

2. **Build your first project by running `emily build`.**
   - Give your project a name. Write a name and press enter.  
[[images/quick-start/v1.1.0/project-name.PNG]]  
   - Select which template you want to use. Select: _API - Simple project with API set up and ready_  
[[images/quick-start/v1.1.0/project-template.PNG]]  
   - Select which project you want to create.
       - If you are on an Ubuntu based system, with an Nvidia GPU and the correct Nvidia dependencies installed you will initially be asked if you want to access the GPU within the container. __Note: Images with GPU enabled are much larger than images without.__
       - Next select the project type. For now lets select: _Slim (contains general Machine Learning packages)_
[[images/quick-start/v1.1.0/project-image.PNG]] 
       - Then select if and which type of deep learning platform you wish to use. For now lets select: _No deep learning platform_
[[images/quick-start/v1.1.0/project-DL.PNG]] 
   - Lastly we will select which editor we want to use. Select: _Visual Studio Code_   
[[images/quick-start/v1.1.0/project-editor.PNG]]  

   Your project will now be opened. The first opening might take a while as it has to download the Docker image.   
   Congratulations you have now made your first Emily project.  
   You can see a list of all your projects by running `emily list` and select a project to open by running `emily open`

3. **Open Jupyter Notebook with Emily**
   - Download a Notebook e.g. one of the [scikit-learn examples](https://scikit-learn.org/stable/). Alternatively use one of your own Notebooks.
   - run `emily open <path-to-notebook-file>` e.g. `emily open ./my-notebook.ipynb`
   - Select which Docker image to use. Unless you know the notebooks requires PyTorch, Tensorflow and/or GPU. Select: _Slim (contains general Machine Learning packages)_. __NOTE: If you wish to access the GPU within the container select an image with the CUDA tag.__
   - Lastly we will select which editor we want to use. Select: _Jupyter Notebook_ or _Jupyter Lab_. Alternatively, select _Visual Studio Code__ as it is also able to run Jupyter Notebooks.  
[[images/quick-start/v1.1.0/project-editor-jupyter.PNG]]  
   The Notebook will now be opened, ready to use.
   