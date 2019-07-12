Setting up a swarm stack:
 
`docker stack deploy --compose-file docker-compose.yaml quadstack`

Mongo-seed service should run once and only once (specified in the docker-compose.yaml by `restart-policy: {condition: on-failure}`)