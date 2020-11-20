**Note:** Currently the Nvidia Docker installation process only works for Linux based operating systems and is only tested on Ubuntu 20.04.1 LTS.
1. Run Emily doctor by typing `emily doctor` into a terminal and pressing enter.  
2. If Emily doctor reports `Nothing to fix!` following its analysis, everything needed to create a CUDA supported project is already installed, and no further action is required.  
   [[images/setup-nvidia-docker/nothing-to-fix.png]]  
Alternatively it could also show green ticks in the fields shown in the image below. This shows that Nvidia docker and all its direct dependencies ([Docker](https://github.com/amboltio/emily-cli/wiki/How-to-set-up-Docker-with-Emily) and [Nvidia Driver](https://github.com/amboltio/emily-cli/wiki/How-to-set-up-Nvidia-Driver-with-Emily)) have been installed.  
   [[images/setup-nvidia-docker/after-installation.png]]  
3. If Nvidia Docker has a yellow X next to it, Nvidia Docker is not installed and Emily doctor can install it for you.  
   [[images/setup-nvidia-docker/dependencies-installed-fix-nvidia-docker-prompt.png]]  
Press `y` to allow Emily to install a Nvidia Docker for you.  
4. Select Nvidia Docker in the menu that appears and press `space` to mark it with a green tick and then pressing `enter`.  
   [[images/setup-nvidia-docker/select-nvidia-docker-dependencies-not-installed.png]]  
   - Nvidia Docker requires [Docker](https://github.com/amboltio/emily-cli/wiki/How-to-set-up-Docker-with-Emily) and an [Nvidia Driver](https://github.com/amboltio/emily-cli/wiki/How-to-set-up-Nvidia-Driver-with-Emily) installed, however these do not need to be manually selected as the Nvidia Docker installation process will automatically prompt for their installation. Simply follow the installation steps for these.  
5. Following the installation steps for [Docker](https://github.com/amboltio/emily-cli/wiki/How-to-set-up-Docker-with-Emily) and [Nvidia Driver](https://github.com/amboltio/emily-cli/wiki/How-to-set-up-Nvidia-Driver-with-Emily)(If these were not already installed) the Nvidia Docker installation process will look as shown, no action is required.  
   [[images/setup-nvidia-docker/nvidia-docker-installation.png]]  
   - If during the installation, [Docker](https://github.com/amboltio/emily-cli/wiki/How-to-set-up-Docker-with-Emily) and/or [Nvidia Driver](https://github.com/amboltio/emily-cli/wiki/How-to-set-up-Nvidia-Driver-with-Emily) were installed a reboot is required. Hence you will be asked if you want to reboot.  
   [[images/setup-nvidia-docker/nvidia-docker-restart-prompt.png]]  
Press `y` to reboot the computer.  
**Note:** If you do not allow Emily to reboot the computer, make sure you do it yourself before continuing to use Emily!
