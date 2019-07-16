### Jenkins Installation
Install Jenkins on your manager node. Some useful scripts to install docker and Jenkins can be found [here](https://github.com/Monika-Mistry/scripts).

### Jenkins Job
Setting up a Jenkins job to update when there are any changes to server or client code:

```
/usr/local/bin/docker-compose build client server

/usr/local/bin/docker-compose push client server

docker service update --image localhost:5000/qamattjohunt/playground quadstack_server

docker service update --image localhost:5000/qamattjohunt/react quadstack_client
```

This job will build new docker images for the server and client and then push them to your local registry.
 
And then your docker swarm stack server and client services will be updated with the newly built images.

