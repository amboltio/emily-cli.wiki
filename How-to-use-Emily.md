When Emily has been [[installed|How to install Emily]] and [[set up|How to set up Emily]], you can start to use it.  

# Emily commands

Start by running `emily` in the terminal. This will provide you with a welcome message as seen below.  
[[images/use-guide/welcome_message.PNG]]  
You can see in the bottom of the welcome message that you can get more information by running `emily --help` or `--help` on any Emily sub-command. 

As stated in [["How to set up Emily"|How to set up Emily]] you can run `emily doctor` to check if all requirements are met and `emily doctor fix` to let Emily fix any missing requirements.

If you no longer wish to use Emily, `emily uninstall` can be used to [[uninstall|How to uninstall Emily]] Emily.

# Emily projects

You can [[build|How to build an Emily project]] three different types of projects using Emily. These are "pure", "api" and "ml-api" and will create an empty project, a project with basic API endpoints, and a project with machine learning templates and endpoints, respectively. To build a project simply run `emily build <type>` where type should be which of the three is desired. 

When you have created projects use `emily list` to get a list of existing projects. 
[[images/use-guide/emily_list.PNG]]  
You can then use `emily open <id|name|path>` to open an existing project and `emily remove <id|name|path>` to remove one. Here `<id|name|path>` means you can specify the project either using the project id, name or path.