# Microsoft Azure Cloud

### Create a resource group
`az group create --name AKS`

### Using Azure Kubernetes Services (AKS)
Create a managed kubernetes cluster:

`az aks create --name aks -g AKS --node-count 2`

Get access to your kubernetes cluster:

`az aks get-credentials --name aks -g AKS`