**Note:** Currently the Nvidia Docker installation process only works for Linux based operating systems and is only tested on Ubuntu 20.04.1 LTS.

1. To install Nvidia Docker run `emily install-requirements` this will prompt you to install all needed requirements including Nvidia Docker.

2. You will be prompted for confirmation. Press `y` to proceed with the installation.

   [[images/setup-nvidia-docker/v0.2.5/nvidia-docker-install-prompt.png]]

3. Following the installation steps for [Docker](install-docker-with-emily) and [Nvidia Driver](install-nvidia-driver-with-emily)(If these were not already installed) the Nvidia Docker installation process will look as shown, no action is required.  

   [[images/setup-nvidia-docker/v0.2.5/nvidia-docker-installation-steps.png]]

4. After installing Nvidia Docker the Docker service may need to be restarted. Press `y` to let Emily restart the Docker service for you.

   [[images/setup-nvidia-docker/v0.2.5/restart-docker-service.png]]