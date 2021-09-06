1. Download the Emily executable from the [Emily website](https://ambolt.io/home-work-together/emily/).

2. Double-click the `emily-installer.exe` file.

3. You will now be presented with the Emily setup wizard.

   [[images/install-windows/windows-installer-v1.1.0/welcome-screen.PNG]]

4. Go through the wizard to complete the installation 

   * During the setup you will be presented with the following screen

      [[images/install-windows/windows-installer-v1.1.0/dependencies-screen.PNG]]

      * For Emily to work it is important that you have Docker.  
        Hence it is highly recommended that you keep these checked off even if you have them installed already.  
        If you do not install them, Emily will ask you to install them using the `emily doctor` command.

      * By default Emily will install _Visual Studio Code_. However if you prefer to use _PyCharm_ as your editor simply enable the installation of _PyCharm_.

      * The _Allow sending anonymous usage data_ is also checked off. The data sent is completely anonymous, and is used by the Emily team to immediately detect bugs and evaluate the value of new features based on our users' usage patterns. 

5. During the installation Emily a terminal will pop up installing the selected requirements

   * During this part of the installation you will prompted for admin rights. This is required to install Docker and its dependencies.

   * The installation of these (especially Docker) will take some time so please be patient.

6. Congratulations, you have now successfully installed Emily! 

   * To start using Emily search for "Emily" and click on the app called "Emily" or simply type in "emily" in your preferred terminal e.g. command prompt or powershell  
      [[images/install-windows/windows-installer-v0.2.5/search.png]]

7. You should now be presented with the **Emily Welcome** screen seen below and you can start using Emily
      [[images/install-windows/windows-installer-v1.1.0/emily-welcome.PNG]]
