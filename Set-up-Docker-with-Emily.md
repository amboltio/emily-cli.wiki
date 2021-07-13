1. To setup Docker run `emily install-requirements` this will prompt you to install all needed requirements including Docker

2. You will be prompted for confirmation. Press `y` to proceed with the installation.

   [[images/setup-docker/v0.2.5/docker-install.png]]

3. You will be prompted for sudo password. Enter it and press enter.

   [[images/setup-docker/v0.2.5/sudo.png]]

   A series of installation steps will appear. Wait for them to finish.

   [[images/setup-docker/v0.2.5/docker-install-steps.png]]

4. Next we must assign root privileges to Docker and a warning will appear. Read it carefully and then press `y` to continue.

   [[images/setup-docker/v0.2.5/docker-permission-warning.png]]

5. After the permissions have been added the Docker may need to be restarted. Press `y` to continue.

   [[images/setup-docker/v0.2.5/docker-restart-required.png]]

8. Next you will be asked whether you want to install Docker Compose. This is necessary for Emily to work, so press `y` to agree to install it.

   [[images/setup-docker/setup-docker8.png]]

   Docker Compose will now be installed.

   [[images/setup-docker/setup-docker9.png]]

9. If you already have Docker installed using `Snap` this instance of Docker must be removed. Press `y` to allow Emily to remove it.

   [[images/setup-docker/v0.2.5/snap-must-be-removted.png]]

9. Congratulations, you have now successfully installed Docker with Emily! 

10. Depending on the components installed you may need to restart your computer.

   [[images/setup-docker/v0.2.5/reboot-required.png]]

  

   You can press `y` to automatically restart your computer now, or press `n` if you do not wish to restart your computer now, but will do so later.