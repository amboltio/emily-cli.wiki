This guide will show you how to install Emily on a Ubuntu machine.

1. Download the Emily executable from (link) (Note: check executable permissions when download link is created, i.e. whether chmod +x is necessary)

2. Open a terminal and go to the folder where the Emily executable was downloaded to. For example, if it was downloaded into the Downloads folder, enter `cd ~/Downloads` into the terminal.
   1. **For macOS users:** Move the `emily` executable into a non-restricted directory, e.g. `mkdir ~/dev && mv ~/Downloads/macos/emily ~/dev`

3. Now run the Emily executable by typing `./emily`. You will be greeted by the following message.

   [[images/install-linux/install1.png]]

   Agree to install by pressing `y`.

4. Choose where the configuration files for Emily will be installed. By default, this will be in `~\.emily`. If you want to use the default path, simply press enter. Otherwise, write the installation path that you would like, and press enter.

   [[images/install-linux/install2.png]]

5. Choose where the executable files for Emily will be installed. By default, this will be in `/usr/local/bin/emily`. If you want to use the default path, simply press enter. Otherwise, write the installation path that you would like, and press enter.

   [[images/install-linux/install3.png]]

6. Next you will be prompted to input your password. This is because Emily needs to run commands with sudo permission in order to install files correctly. Simply input your password and press enter.

   [[images/install-linux/install4.png]]

7. Emily has now been installed on your computer, congratulations! In order to run Emily, simply type `emily` into your terminal and press enter. You may have to restart your terminal for the changes to take effect.

   [[images/install-linux/install5.png]]