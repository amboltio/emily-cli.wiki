# Setup

To create a pure/empty project you can simply run `emily build pure` which will start the creation of the project. Before it can start however you will be prompted with questions on how to configure the project. You can avoid these prompts by detailing the configuration using flags. Details on these flags can be found by running `emily build pure --help`.  
[[images/pure/help.PNG]]  
In this guide we will run `emily build pure` without any flags set.  

1. Initially you will be asked what the project name should be. In this example it will name it `my_pure_project` and hit enter.  
[[images/pure/name2.PNG]]  
2. You will now be asked which Emily image you want to use. An image is a collection of all the software libraries that will be available when developing your application in Emily. The slim Emily image does not contain libraries that are often used in deep learning, such as PyTorch, however it is much smaller than the full Emily image, which does contains libraries for deep learning. Use the `arrow keys` to select which image you want and press `enter`. For this example we will select slim.  
[[images/pure/image.PNG]]  
   1. If you choose the full Emily image, and you are on a Linux based system, you will be asked whether you want the project to have GPU and Nvidia CUDA support. This means that you can use your graphics card as additional processing power, which is often useful for computationally heavy deep learning tasks such as computer vision. Select the option that you want and press `enter`.  
[[images/setup-project/setup-project2.png]]
3. Next you will be asked if you want to mount a local drive to the Emily container you are creating. This allows you to move data into the Emily container so that it can be easily used in the created Emily project. Press `y` if you want to mount local data to the project, and `n` if you do not.  
[[images/pure/mount.PNG]]  
   1. If you said yes to mounting data, you will be prompted for the path to mount. Let's say your data is in a folder called data in the current directory. In this case, you would write `data`.  
[[images/pure/mount2.PNG]]  
4. Lastly, you will be asked whether you want to automatically start VSCode and Docker now and open your project. If you do simply press `Y`. If not, you can press `n` and start these manually later using `emily open`.  
[[images/pure/autostart.PNG]]  
5. When the project is opened in VSCode the following prompts might pop up in the bottom right corner.  
[[images/pure/pure-rebuild2.PNG]]  
[[images/pure/pure-reload.PNG]]  
In that case click _Rebuild_ and _Reload Window_, respectively.  
# Contents
The newly created project will now contain the files shown in the image below.  
[[images/pure/contents.PNG]]  
This project is essentially empty and the only file of note is `main.py` which is a simply _hallo world_ script as seen below:
```python
if __name__ == '__main__':
    print("Hello World!")
```
You will have setup an API yourself. If you want the API setup automatically simply call `emily build api`(see the [[API guide|API]]) instead of `emily build pure`.