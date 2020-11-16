This guide will show you how to install Emily on a Ubuntu machine.

1. Download the Emily executable from the [Emily website](https://ambolt.io/home-work-together/emily/).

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

**Note:** When first running `emily`, you will be prompted for whether or not you want to upload anonymous usage data to the Emily team. 
The data sent is completely anonymous, and is used by the Emily team to immediately detect bugs and evaluate the value of new features based on our users' usage patterns. 
Press `n` to deny, or press any other button to confirm. You can always turn Emily's telemetry on or off with `emily telemetry on` or `emily telemetry off`. 
[[images/install/emily-telemetry-after-install.png]]