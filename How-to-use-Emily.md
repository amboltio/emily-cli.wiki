When Emily has been [[installed|How to install Emily]] and [[setup|How to set up Emily]] you can start to use it.  

Start by running `emily` in the terminal. This will provide you with a welcome message as seen below.  
[[images/use-guide/welcome_message.PNG]]  
As stated in bottom of the welcome message you can get more information by running `emily --help` and `--help` on any Emily sub-command. 

As stated in [["How to set up Emily"|How to set up Emily]] you can run `emily doctor` to check if all requirements are met and `emily doctor fix` to let Emily fix any missing requirements. 

You build three different types of projects using Emily. These are "pure", "api" and "ml-api" and will create an empty project, a project with basic API endpoints and a project with machine learning templates and endpoints, respectively. To build a project simply run `emily build <type>` where type should be which of the three is desired. 

When you have created projects use `emily list` to get a list of existing projects. 
[[images/use-guide/emily_list.PNG]]  
You can then use `emily open <id|name|path>` to open a existing project and `emily remove <id|name|path>` to remove one. Here `<id|name|path>` means you can specify the project either using the project id, name or path.  
Lastly `emily uninstall` can be used to [[uninstall|How to uninstall Emily]] Emily. 