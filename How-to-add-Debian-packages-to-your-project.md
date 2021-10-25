1. Make sure you have an Emily project build.

2. Locate the directory of the project.
   * The project folder is the same as the project name, and are often located at the terminals default path.

3. Locate the `.devcontainer` folder and open it
   * If you are using Jupyter, locate the `Dockerfile` in the `.jupyter` folder.
   * If you are using PyCharm, locate the `Dockerfile` in the `.idea` folder.

4. Open the `Dockerfile` using an editor of your choice, e.g. Visual Studio Code.

5. Insert apt-get command in the docker file.
   * The commands should be placed right below the `WORKDIR /workspace` line, <br>where the line `# add installation of Debian packages here` is found.
   * Then the project will be rebuilt with the new Debian packages when the project is opened next time.

6. Open your project using `emily open <project name>`

For more information about modifying the Dockerfile, check out the [Docker Documentation](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#run)

## Examples:

### Install GIT <br>
Often when developing software, you require version control of your software, for instance, using GIT. To install GIT you have to add the following lines to the Dockerfile
```
RUN apt-get -y update && apt-get install -y \
	git
```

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

The final `Dockerfile` will now look as following:
```
COPY requirements.txt /workspace/requirements.txt
WORKDIR /workspace

RUN apt-get -y update && apt-get install -y \
	cmake \
	gcc

# add user with normal permission
RUN adduser --disabled-password --gecos "" emilyuser 
# add user to sudo group
RUN adduser emilyuser sudo
# set no password to sudo group
RUN echo '%sudo ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers
# set emilyuser as current user
USER emilyuser

ENV PATH="/home/emilyuser/.local/bin:$PATH"

RUN pip install --disable-pip-version-check -r requirements.txt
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