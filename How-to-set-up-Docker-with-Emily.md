1. Run Emily doctor with sudo permissions by typing `sudo emily doctor` into a terminal and pressing enter. The reason for running Emily with sudo permissions is that in order for Docker to be integrated with VS Code, Docker must be given sudo permissions.

   **Warning:** This has some security implications for the system you install it on. See the [Docker documentation](https://docs.docker.com/engine/security/#docker-daemon-attack-surface) for more information. Note that you should **never** grant sudo permissions to Docker in a production environment.
2. If Docker has a green tick next to it, Docker is already installed on your computer, and no further action is required.

   [[images/setup-docker/setup-docker1.png]]

3. If Docker has a red X next to it, Docker is not installed on your computer, and Emily doctor can install it for you.

   [[images/setup-docker/setup-docker2.png]]

   Press `y` to allow Emily to install Docker for you.
4. Select `Docker` in the menu that appears and press `space` to mark it with a green tick.

   [[images/setup-docker/setup-docker3.png]]

   4a. In case you forgot to run Emily with `sudo`, you will be given a reminder.

   [[images/setup-docker/setup-docker4.png]]

5. You will be prompted for confirmation. Press `y` to proceed with the installation.

   [[images/setup-docker/setup-docker5.png]]

6. A warning similar to the one at the beginning of this guide will appear. Read it carefully and then press `y` to start the installation.

   [[images/setup-docker/setup-docker6.png]]

7. A series of steps will now be executed to install Docker on your machine. Wait for them all to finish.

   [[images/setup-docker/setup-docker7.png]]

8. Next you will be asked whether you want to install Docker Compose. This is necessary for Emily to work, so press `y` to agree to install it.

   [[images/setup-docker/setup-docker8.png]]

   Docker Compose will now be installed.

   [[images/setup-docker/setup-docker9.png]]

9. Congratulations, you have now successfully installed Docker with Emily! In order to start using it, you must first restart your computer.

   [[images/setup-docker/setup-docker10.png]]

   You can press `y` to automatically restart your computer now, or press `n` if you do not wish to restart your computer now, but will do so later.

   [[images/setup-docker/setup-docker11.png]]