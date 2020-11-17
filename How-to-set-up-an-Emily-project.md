1. Open a terminal and enter `emily build api projectname`, where `projectname` is the name of your project. For example, if you want to make a spam classifier, you might type `emily build api spam-classifier`. For this guide, we will make a project called `test-project`.

2. You will now be asked which Emily image you want to use. An image is a collection of all the software libraries that will be available when developing your application in Emily. The slim Emily image does not contain libraries that are often used in deep learning, such as PyTorch, however it is much smaller than the full Emily image, which contains libraries for deep learning. Use the `arrow keys` to select which image you want and press `enter`.

   [[images/setup-project/setup-project1.png]]

   2a. If you choose the full Emily image, you will be asked whether you want the project to have GPU and Nvidia CUDA support. This means that you can use your graphics card as additional processing power, which is often useful for computer vision tasks. Select the option that you want and press `enter`.

   [[images/setup-project/setup-project2.png]]

4. Next you will be asked if you want to mount a local drive to the Emily container you are creating. This allows you to move data into the Emily container so that it can be easily used in the created Emily project. Press `y` if you want to mount local data to the project, and `n` if you do not want this.

   [[images/setup-project/setup-project3.png]]

   4a. If you said yes to mounting data, you will be prompted for the path to mount. Let's say your data is in a folder called `data` in `/home/user/Documents`. In this case, you would write `/home/user/Documents/data`.

   [[images/setup-project/setup-project4.png]]

5. Lastly you will be asked whether you want to automatically start CS Code and Docker now. If not, you can press `n` and start these manually later. It is easiest to accept by pressing `y`, in which case VS Code will open.

   [[images/setup-project/setup-project5.png]]

   5a. If you pressed `y`, Docker will now start downloading the image that was chosen in step 2. This may take a while, especially if the full image was chosen. Subsequent builds will be faster, since the images will have already been downloaded.

   [[images/setup-project/setup-project6.png]]

   5b. After Docker has downloaded the image, VS Code will open.

   [[images/setup-project/setup-project7.png]]

   You may see a notice in the bottom-right corner saying
   "Configuration file(s) have changed: ./docker-compose.yml. The container might need to be rebuilt to apply the changes."
   If this is the case, press the "Rebuild" button to rebuild the container and reload VS Code.

   5c. You can now test to see if the project works. Open a terminal by going to the top menu in VS Code and select Terminal -> New Terminal. In this terminal, enter `python api.py` and press `enter`. Now open another terminal in the same way as before and type `curl http://127.0.0.1:4242/api/health`. If you see the following output, then congratulations, your Emily project is ready to get started!

   [[images/setup-project/setup-project8.png]]