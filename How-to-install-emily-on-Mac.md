This guide will show you how to install Emily on a Mac.

1. Download the Emily executable from the [Emily website](https://ambolt.io/emily).

2. Open a terminal and run `~/Downloads/emily` to launch the installer. 

   * If you have not downloaded Emily before, Emily cannot be opened because it is not yet whitelisted by your computer. Press cancel:

      [[images/install-mac/emily-cannot-open.png]]
   * If the above happens, open `Security & Privacy`, open the `General` tab and allow `emily` to be executed.:

      [[images/install-mac/emily-allow-open.png]]
   * Run `~/Downloads/emily` again. Emily will ask you to run another command, as the Downloads folder is protected on macOS systems (this is only a temporary workaround). Run the command Emily provides:

      [[images/install-mac/emily-install-from-downloads.png]]
   * After running the provided command, confirm:
      1. where the Emily configuration files should be installed, and
      2. where the `emily` exeuctable should be installed. 

   Press enter to confirm the default locations, or enter any path to override the default. If using non-default paths, make sure the `emily` executable can be located from your `PATH` environment variable.
      [[images/install-mac/emily-successfully-installed.png]]

Emily has now been installed on your computer, congratulations! In order to run Emily, simply type `emily` into your terminal and press enter.

**Note:** When first running `emily`, you will be prompted for whether or not you want to upload anonymous usage data to the Emily team. 
The data sent is completely anonymous, and is used by the Emily team to immediately detect bugs and evaluate the value of new features based on our users' usage patterns. 
Press `n` to deny, or press any other button to confirm. You can always turn Emily's telemetry on or off with `emily telemetry on` or `emily telemetry off`. 
[[images/install/emily-telemetry-after-install.png]]