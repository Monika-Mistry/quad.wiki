# Managing the Kubernetes

### Starting/Updating:

`kubectl apply -f mongo/`

`kubectl apply -f server/`

`kubectl apply -f client/`

`kubectl apply -f nginx/`


### Removing:

`kubectl delete -f mongo/`

`kubectl delete -f server/`

`kubectl delete -f client/`

`kubectl delete -f nginx/`

# Nginx
We want the ability to set up more than one instance so we use a deployment. [deployment.yaml](https://github.com/Monika-Mistry/quad/blob/master/nginx/deployment.yaml) describes how to set up the containers for your deployment for **nginx** and how many.

[service.yaml](https://github.com/Monika-Mistry/quad/blob/master/nginx/service.yaml) sets up a Load Balancer service to allow communication between the end-user and the application. It also manages the load from user requests.

[config-map.yaml](https://github.com/Monika-Mistry/quad/blob/master/nginx/config-map.yaml) defines a default nginx.conf for the application.

# Server
We want the ability to set up more than one instance so we use a deployment. [deployment.yaml](https://github.com/Monika-Mistry/quad/blob/master/server/deployment.yaml) describes how to set up the containers for your deployment for **server** and how many.

[service.yaml](https://github.com/Monika-Mistry/quad/blob/master/server/service.yaml) sets up a cluster-IP service to allow communication within the kubernetes cluster with the database.

# Client
We want the ability to set up more than one instance so we use a deployment. [deployment.yaml](https://github.com/Monika-Mistry/quad/blob/master/client/deployment.yaml) describes how to set up the containers for your deployment for **client** and how many.

[service.yaml](https://github.com/Monika-Mistry/quad/blob/master/client/service.yaml) sets up a cluster-IP service to allow communication within the kubernetes cluster with the database.

# Database
### Setting up the database
Setting up a single instance of the database:
We only want one instance of the database so we use a pod. [pod.yaml](https://github.com/Monika-Mistry/quad/blob/master/mongo/pod.yaml) describes how to set up the pod for the **mongo database**.

Setting up the service for the database:

[service.yaml](https://github.com/Monika-Mistry/quad/blob/master/mongo/service.yaml) sets up a cluster-IP service to allow communication within the kubernetes cluster with the database.

### Populating the database
