# Setting up a swarm stack:

### docker-compose.yaml
As build instructions in the docker-compose.yaml are ignored with docker swarm stacks. Images for the services must first be built and pushed to the local registry.

Build the images:

`docker-compose build server client`

Set-up a local registry:

`docker run -d -p 5000:5000 --name registry registry:v2`

Push to the local registry:

`docker-compose push`

### Deploying a docker swarm stack:

`docker stack deploy --compose-file docker-compose.yaml quadstack`

_NOTE: Mongo-seed service should run once and only once when the stack is first deployed_

### Taking down your docker swarm stack:

`docker stack rm quadstack --rmi all`

This will undeploy the stack and remove all the containers and images built for its' deployment.