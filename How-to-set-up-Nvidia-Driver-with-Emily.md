1. Run Emily doctor by typing `emily doctor` into a terminal and pressing enter.  
**Note:** Currently the Nvidia Driver installation process only works for Linux based operating systems and is only tested on Ubuntu 20.04.1 LTS
2. If Nvidia Driver has a green tick next to it, a compatible Nvidia driver is already installed on your computer, and no further action is required.  


3. If Nvidia Driver has a yellow X next to it, a compatible Nvidia driver is not installed on your computer, and Emily doctor can install it for you.
IMAGE HERE 
Press `y` to allow Emily to install a compatible Nvidia Driver for you.  
4. Select `Nvidia Driver` in the menu that appears and press `space` to mark it with a green tick and then pressing `enter`.
IMAGE HERE
5. The installation process will now start.  
5a. If you have no Nvidia driver installed.  
    * Emily will ask you if it can install a compatible Nvidia driver for you.  
IMAGE HERE
Press `y` to allow Emily to install the Nvidia Driver for you.
    * Next you will be prompted to input your password. This is because Emily needs to run commands with sudo permission in order to install the Nvidia driver. Simply input your password and press enter.
    * Emily will now start to install the Nvidia driver. As stated this might take some time.
5b. If you have an incompatible Nvidia driver installed.  
    * 
5c. If you dont have a GPU compatible with the supported CUDA version(s)  
6. Following the installation of a new Nvidia driver a reboot is required for the driver to take effect.  
Hence you will be asked if you want to reboot.  
IMAGE HERE
Press `y` to reboot the computer.  
**Note:** If you do not allow Emily to reboot the computer make sure you do it yourself before continuing to use Emily!