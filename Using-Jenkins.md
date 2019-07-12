Jenkins Job Build to update when there are changes to server or client code:


***

`/usr/local/bin/docker-compose build client server
/usr/local/bin/docker-compose push client server
docker service update --image localhost:5000/qamattjohunt/playground quadstack_server
docker service update --image localhost:5000/qamattjohunt/react quadstack_client`

***
