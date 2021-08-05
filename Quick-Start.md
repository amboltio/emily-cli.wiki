After Emily has been [[installed|Install Emily]] along with its requirements [[requirements|Install Emily requirements]], you can start to use it.  

1. **Start by running `emily` in the terminal.**  
This will provide you with a welcome message as seen below.  
[[images/general/v0.2.5/welcome-message.png]]  
You can also run `emily --help` to get more information about the `emily` command along with its sub-commands.  
Furthermore you can get more information for any sub-command by running `emily <sub-command> --help`

2. **Build your first project by running `emily build`.**
   - Give your project a name. Write a name and press enter.  
[[images/quick-start/v0.2.5/build-project/project-name.png]]  
   - Select which template you want to use. Select: _API - Simple project with API set up and ready_  
[[images/quick-start/v0.2.5/build-project/select-template-api.png]]  
   - Select which Docker image you want to use. Select: _Slim (For non-deep learning projects)_  
[[images/quick-start/v0.2.5/build-project/select-image-slim.png]]  
   - Lastly we will select which editor we want to use. Select: _Visual Studio Code_   
[[images/quick-start/v0.2.5/build-project/select-editor-vscode.png]]  

   Your project will now be opened. The first opening might take a while as it has to download the Docker image.   
   Congratulations you have now made your first Emily project.  
   You can see a list of all your projects by running `emily list` and select a project to open by running `emily open`

3. **Open Jupyter Notebook with Emily**
   - Download a Notebook e.g. one of the [scikit-learn examples](https://scikit-learn.org/stable/). Alternatively use one of your own Notebooks.
   - run `emily open <path-to-notebook-file>` e.g. `emily open ./my-notebook.ipynb`
   - Select which Docker image to use. Unless you know the notebooks requires PyTorch or Tensorflow. Select: _Slim (For non-deep learning projects)_  
[[images/quick-start/v0.2.5/build-project/select-image-slim.png]]  
   - Lastly we will select which editor we want to use. Select: _Jupyter Notebook_ or _Jupyter Lab_  
[[images/quick-start/v0.2.5/build-project/select-editor-jupyter.png]]  
   The Notebook will now be opened, ready to use.
   