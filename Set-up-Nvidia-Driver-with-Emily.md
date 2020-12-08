**Note:** Currently the Nvidia Driver installation process only works for Linux based operating systems and is only tested on Ubuntu 20.04.1 LTS.
1. Run Emily doctor by typing `emily doctor` into a terminal and pressing enter.  
2. If Nvidia Driver has a green tick next to it, a compatible Nvidia driver is already installed on your computer, and no further action is required.  
   [[images/setup-nvidia-driver/general/nvidia installed.png]]
3. If Nvidia Driver has a yellow X next to it, a compatible Nvidia driver is not installed on your computer, and Emily doctor can install it for you.  
   [[images/setup-nvidia-driver/general/nvidia-driver-not-installed-fix.png]]  
Press `y` to allow Emily to install a compatible Nvidia Driver for you.  
4. Select `Nvidia Driver` in the menu that appears and press `space` to mark it with a green tick and then pressing `enter`.  
   [[images/setup-nvidia-driver/general/select-nvidia-driver-fix.png]]
5. The installation process will now start.  
   1. **If you have no Nvidia driver installed.**  
      - Emily will detect the GPU(s) and check if they are compatible. If they are not compatible see (5.iii.).  
      - Emily will then ask you if it can install a compatible Nvidia driver for you.  
      [[images/setup-nvidia-driver/no driver/install-nvidia-prompt.png]]  
    Press `y` to allow Emily to install the Nvidia Driver for you.
      - Next you will be prompted to input your password. This is because Emily needs to run commands with sudo permission in order to install the Nvidia driver. Simply input your password and press enter.  
       [[images/setup-nvidia-driver/general/sudo-prompt.png]]
      - Emily will now start to install the Nvidia driver. As stated this might take some time.  
       [[images/setup-nvidia-driver/no driver/nvidia-installation.png]]  
   2. **If you have an incompatible Nvidia driver installed.**  
      - Emily will detect the GPU(s) and check if they are compatible. If they are not compatible see (5.iii.).  
      - Emily will then ask you if it can install a compatible Nvidia driver for you.  
       [[images/setup-nvidia-driver/non compatible driver/install-nvidia-prompt.png]]  
    Press `y` to allow Emily to install the Nvidia Driver for you.
      - Next you will be prompted to input your password. This is because Emily needs to run commands with sudo permission in order to install the Nvidia driver. Simply input your password and press enter.  
       [[images/setup-nvidia-driver/general/sudo-prompt.png]]
      - Emily will then ask permission to uninstall your currently installed nvidia driver.  
       [[images/setup-nvidia-driver/non compatible driver/uninstall-current-nvidia-prompt.png]]  
    Press `y` to allow Emily to uninstall the current Nvidia Driver.
      - Next you will be prompted to input your password. This is because Emily needs to run commands with sudo permission in order to uninstall the current Nvidia driver. Again input your password and press enter.  
       [[images/setup-nvidia-driver/general/sudo-prompt.png]]
      - Emily will now start to uninstall the current Nvidia driver. As stated this might take some time.  
       [[images/setup-nvidia-driver/non compatible driver/removing-current-nvidia.png]]
      - Emily will now start to install the Nvidia driver. As stated this might also take some time.  
   [[images/setup-nvidia-driver/non compatible driver/installing-nvidia.png]]  
   3. **If you dont have a GPU compatible with the supported CUDA version(s)**  
      - When starting the Nvidia driver fix Emily will automatically detect the Nvidia GPU(s) on the system.  
it will write out `<GPU name> is capable: [true | false]`.  
If `true` the GPU is compatible with the needed Nvidia driver.  
If `false` it is not comatible with the needed Nvidia driver.
     - It might also state `Could not find GPU!` if this is the case the GPU name could not be found in the database. If this happens please contact the Emily team.
6. Following the installation of a new Nvidia driver a reboot is required for the driver to take effect.  
Hence you will be asked if you want to reboot.  
   [[images/setup-nvidia-driver/general/nvidia-driver-restart-prompt.png]]  
Press `y` to reboot the computer.  
**Note:** If you do not allow Emily to reboot the computer make sure you do it yourself before continuing to use Emily!