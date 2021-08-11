- First we need to make sure the project files are copied into the Docker image.
  - Copy the Dockerfile from the .devcontainer folder into the main project folder.
  - Add the following lines to the end of the new Dockerfile:

    `COPY . /workspace`

    `CMD /bin/sh -c "while sleep 1000; do :; done"`

- Upload project image to repository (public or private)
  - Login to Docker hub (or create a profile first if you don't have one).
  - Create a repository by clicking the "Create Repository" button in the top-right corner (see [here](https://docs.docker.com/docker-hub/repos/) for details). Choose any name you like for the repository.
  - Now build the image with `docker build -t <docker hub username>/<repo name> .`
  - Before you can push the image, log in using the docker CLI `docker login -u <username> -p <password>`
  - Finally push the image `docker push <docker hub username>/<repo name>`

- Run `emily deploy <project name>`
- In the `docker-compose.prod.yml` file that was generated, make the following changes:
  - Replace `image` value with `<docker hub username>/<repo name>`.
  - Replace `version` value with `3.5`.
  - Remove `volumes`.
  - If you chose not to enable GPU functionality for deployment, remove `runtime` and `IPC`.
- Before continuing, make sure that docker-compose V2 is turned off. You can do this by `docker-compose disable-v2`
- kompose does not work with environment variables, so we first convert to include env variables directly in yaml file:
`docker-compose --env-file .prod.env -f docker-compose.prod.yml config > docker-compose-resolved.yaml`
- Run `kompose convert -f docker-compose-resolved.yaml` (kompose installation: https://kompose.io/installation/) to get a number of yaml files:
  - `<image name>-prod-claim0-persistentvolumeclaim.yaml`
  - `<image name>-prod-deployment.yaml`
  - `<image name>-prod-network-networkpolicy.yaml`
  - `<image name>-prod-service.yaml`
- Now we can deploy the service to kubernetes (kubectl installation: https://kubernetes.io/docs/tasks/tools/): `kubectl apply -f - <image name>-prod-claim0-persistentvolumeclaim.yaml,<image name>-prod-deployment.yaml,<image name>-prod-network-networkpolicy.yaml,<image name>-prod-service.yaml`
  - If you get an error saying `no matches for kind "NetworkPolicy" in version "extensions/v1beta1"`, change `apiVersion` in the file `<image name>-prod-network-networkpolicy.yaml` to `networking.k8s.io/v1`. This appears to be an error with kompose.