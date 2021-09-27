1. Make sure you have an Emily project build.

2. Locate the directory of the project.
   * The project folder is the same as the project name, and are often located at the terminals default path.

3. Locate the `.devcontainer` folder and open it

4. Open the `Dockerfile` using an editor of your choice, e.g. Visual Studio Code.

5. Insert apt-get command in the docker file.
   * Then the project will be rebuilt with the new Debian packages when the project is opened next time

6. Open your project using `emily open <project name>`
   * The package should now be installed and ready for use, if any errors in encountered please make sure any necessary repositories are downloaded first.

## Examples:

### Install CMAKE <br>
When installing additional python packages, some packages are not compiled beforehand and needs to be compiled, for instance by using CMAKE.
To install CMAKE you have to add the following lines to the `Dockerfile`
```
RUN apt-get -y update && apt-get install -y \
	cmake
```
if you want to install multiple Debian packages, for instance installing both CMAKE and GCC, you can specify more packages by adding `\`:
```
RUN apt-get -y update && apt-get install -y \
	cmake \
	gcc
```

### Install Node.js <br>
Installing packages, that cannot directly be installed using apt-get, for instance, Node.js requires downloading a specific repository first.
Add the following lines to the `Docerfile` in the `.devcontainer` folder.
```
RUN curl -sL https://deb.nodesource.com/setup_<version>.x | bash - 
RUN apt-get -y update && apt-get install -y \
	nodejs
```
Remember to change the `<version>` to the desired version of Node.js, 4,8,12, etc.
To install version 12 of Node.js use the following lines:
```
RUN curl -sL https://deb.nodesource.com/setup_12.x | bash - 
RUN apt-get -y update && apt-get install -y \
	nodejs
```

For more information about modifying the Dockerfile, check out the [Docker Documentation](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#run)