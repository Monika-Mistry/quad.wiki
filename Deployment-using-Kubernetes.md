# Managing the Kubernetes

### Starting/Updating:

`kubectl apply -f mongo/`

`kubectl apply -f server/`

`kubectl apply -f client/`


### Removing:

`kubectl delete -f path/to/yaml`

# Server

# Client

# Database
### Setting up the database
Setting up a pod for the database:

[pod.yaml](https://github.com/Monika-Mistry/quad/blob/master/mongo/pod.yaml) describes how to set up the pod for the **mongo database**.

Setting up the service for the database:

[service.yaml](https://github.com/Monika-Mistry/quad/blob/master/mongo/service.yaml) sets up a cluster-IP service to allow communication within the kubernetes cluster with the database.

### Populating the database
