**Note:** Currently the Nvidia Driver installation process only works for Linux based operating systems and is only tested on Ubuntu 20.04.1 LTS.

1. To install the needed Nvidia Driver run `emily install-requirements` this will prompt you to install all needed requirements including the Nvidia Driver.

2. The installation process will now start.
   You will encounter one of the following three scenarios. 
   <details closed>
   <summary><b>No Nvidia driver installed</b></summary>
    Emily will detect the GPU(s) and check if they are compatible. If they are not compatible see (5.iii.).  
        Otherwise you will be presented with the following.

  
      [[images/setup-nvidia-driver/v0.2.5/no-driver.png]]
 

      - Emily will then ask you if it can install a compatible Nvidia driver for you.
  
      [[images/setup-nvidia-driver/v0.2.5/install-compatible-driver.png]]
 
    Press `y` to allow Emily to install the Nvidia Driver for you.
      - Next you will be prompted to input your password. This is because Emily needs to run commands with sudo permission in order to install the Nvidia driver. Simply input your password and press enter.
  
         [[images/setup-docker/v0.2.5/sudo.png]]  

      - Emily will now start to install the Nvidia driver. This might take some time.
  
      [[images/setup-nvidia-driver/v0.2.5/install-steps.png]]  

      - Finally you will get the following success message.  

      [[images/setup-nvidia-driver/v0.2.5/success.png]]  

   </details>
   <details closed>
   <summary><b>Incompatible Nvidia driver installed </b></summary>
      - Emily will detect the GPU(s) and check if they are compatible. If they are not compatible see (5.iii.).
        Otherwise you will be presented with the following.

      [[images/setup-nvidia-driver/v0.2.5/current-incompatble.png]]
  
      - Emily will then ask you if it can install a compatible Nvidia driver for you.
  
      [[images/setup-nvidia-driver/v0.2.5/install-compatible-driver.png]]
 
    Press `y` to allow Emily to install the Nvidia Driver for you.
      - Next you will be prompted to input your password. This is because Emily needs to run commands with sudo permission in order to install the Nvidia driver. Simply input your password and press enter.  

         [[images/setup-docker/v0.2.5/sudo.png]]  

      - Emily will then ask permission to overwrite your currently installed nvidia driver.  

      [[images/setup-nvidia-driver/v0.2.5/overwrite.png]]

      - Emily will now start to overwrite your current driver with a compatible driver. This might take some time.
  
      [[images/setup-nvidia-driver/v0.2.5/install-steps.png]]  

      - Finally you will get the following success message.  

      [[images/setup-nvidia-driver/v0.2.5/success.png]]  
   </details> 

   <details closed>
   <summary><b>No GPU compatible with the supported CUDA version(s)</b></summary>
      - If you get the following message we have not been able to find a GPU compatible with the supported CUDA version.<br>

      [[images/setup-nvidia-driver/v0.2.5/no-compatible-gpu.png]]  
   If you believe that your GPU should be compatible please contract us or raise an issue on this Github repo.<br>
   Alternatively you can try to install an Nvidia driver <a href="https://docs.nvidia.com/datacenter/tesla/tesla-installation-notes/index.html">manually</a>.

   </details>

3. Following the installation of a new Nvidia driver a reboot is required for the driver to take effect.  
Hence you will be asked if you want to reboot.  
   [[images/setup-nvidia-driver/v0.2.5/restart.png]]  
Press `y` to reboot the computer.  
**Note:** If you do not allow Emily to reboot the computer make sure you do it yourself before continuing to use Emily!