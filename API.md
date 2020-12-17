# Setup

To create an API project you can simply run `emily build api` which will start the creation of the project. Before it can start however you will be prompted with questions on how to configure the project. You can avoid these prompts by detailing the configuration using flags. Details on these flags can be found by running `emily build api --help`.  
[[images/api/help.PNG]]  
In this guide we will run `emily build api` without any flags set.  

1. Initially you will be asked what the project name should be. In this example it will name it `my_api_project` and hit enter.  
[[images/api/name2.PNG]] 
2. You will now be asked which Emily image you want to use. An image is a collection of all the software libraries that will be available when developing your application in Emily. The slim Emily image does not contain libraries that are often used in deep learning, such as PyTorch, however it is much smaller than the full Emily image, which does contains libraries for deep learning. Use the `arrow keys` to select which image you want and press `enter`. For this example we will select slim.  
[[images/pure/image.PNG]]  
   1. If you choose the full Emily image, and you are on a Linux based system, you will be asked whether you want the project to have GPU and Nvidia CUDA support. This means that you can use your graphics card as additional processing power, which is often useful for computationally heavy deep learning tasks such as computer vision. Select the option that you want and press `enter`.  
[[images/setup-project/setup-project2.png]]
3. Next you will be asked if you want to mount a local drive to the Emily container you are creating. This allows you to move data into the Emily container so that it can be easily used in the created Emily project. Press `y` if you want to mount local data to the project, and `n` if you do not.  
[[images/pure/mount.PNG]]  
   1. If you said yes to mounting data, you will be prompted for the path to mount. Let's say your data is in a folder called data in the current directory. In this case, you would write `data`.  
[[images/pure/mount2.PNG]]  
4. Lastly you will be asked whether you want to automatically start VSCode and Docker now and open your project. If you do simply press `Y`. If not, you can press `n` and start these manually later using `emily open`.  
[[images/pure/autostart.PNG]]  
5. When the project is opened in VSCode the following prompts might pop up in the bottom right corner.  
[[images/pure/pure-rebuild2.PNG]]  
[[images/pure/pure-reload.PNG]]  
In that case click _Rebuild_ and _Reload Window_, respectively.  

# Contents
The newly created project will now contain the files shown in the image below.  
[[images/api/contents.PNG]]  
Notably it has a data folder which was mounted during setup and a python file called `api.py`.
Looking at the `api.py` it contains the following code (not including the imports and docstring).  
```python
config_file = 'config.json'
config = json.load(open(config_file))

app = configure_app(config['project_name'], cors={
    r'/api/*': {
        "origins": "*"
    }
})


@app.route('/api/health')
def healthcheck():
    return jsonify({
        'uptime': get_uptime(),
        'status': 'UP',
        'host': config['connection']['host'],
        'port': config['connection']['port'],
    })


@app.route('/api')
def hello():
    return f'The {config["project_name"]} API is running (uptime: {get_uptime()})'

if __name__ == '__main__':
    serve(app, listen=f'{config["connection"]["host"]}:{config["connection"]["port"]}')

```  
As can be seen from the code the `config.json` file is initially loaded and an API is configured.  
Two endpoints are then defined (`/api` and `/api/health`) the first returning the _project name_ and _application uptime_ and the second _application uptime_, _status_, _host IP_ and _host port_.  

Lastly, the script starts a waitress server - serving the application on the _host IP_ and _host port_ contained defined during setup. Waitress is a python implementation of a Web Server Gateway Interface(WSGI) server.

# Usage
You can now start the API by executing the following command from the terminal in VSCode:
```
python api.py
```
Given that you have not changed the _host IP_ and _host port_ form the default settings you should see:
```
Serving on http://0.0.0.0:4242
Serving on http://[::]:4242
``` 
You can now call the `/api` endpoint by running the following command from a bash terminal:
``` 
curl --location --request GET 'http://127.0.0.1:4242/api'
``` 
Alternatively the [Postman](https://www.postman.com/) tool can be used. Download and install this software, and then start it. You do not need to register a user in order to use it. Send a GET request to `http://127.0.0.1:4242/api`. This should return:
``` 
The my_api_project API is running (uptime: 0:00:03.705748)
``` 
You can do the same with the `/api/health` endpoint by running:
``` 
curl --location --request GET 'http://127.0.0.1:4242/api/health'
``` 
or alternatively using [Postman](https://www.postman.com/). This should return:
```json
{
  "host": "*",
  "port": 4242,
  "status": "UP",
  "uptime": "0:00:04.283687"
}
``` 
Now you can start writing your own Emily API by defining your own endpoints and scripts.  
You could for example create an endpoint which returns some data stored in the data folder.