# This is outdated. Please use one of the following:
* [Using core tools with Kore and Osiris](https://github.com/Azure/Kore/wiki/Using-core-tools-with-Kore-and-Osiris)
* [Deploying kore with helm](https://github.com/Azure/Kore/wiki/Deploying-kore-with-helm)

--------------------------------------------------------------------------------

To test out this project you need the following steps:

#### 0. Install Prerequisites
#### 1. Create a kubernetes cluster
#### 2. Deploy Kore
#### 3. Deploy Azure Functions container to your cluster

Currently only azure queue triggers work. For a list of current working scalers check the scalers folder https://github.com/Azure/Kore/tree/master/pkg/scalers

Assuming you have all things setup all you will need is:
```bash
# Install Kore
func kubernetes install
# Deploy your function
func kubernetes deploy --name {deployment-name} --image-name {image-name}
```

More details are below.

## 0. Prerequisites:
### 1. CLI 
You'll need func cli from here: 
* [Windows](https://ahmelsayed.blob.core.windows.net/public/azure-functions-core-tools/Azure.Functions.Cli.win-x64.2.6.1.zip)
* [Linux](https://ahmelsayed.blob.core.windows.net/public/azure-functions-core-tools/Azure.Functions.Cli.linux-x64.2.6.1.zip)
* [Mac](https://ahmelsayed.blob.core.windows.net/public/azure-functions-core-tools/Azure.Functions.Cli.osx-x64.2.6.1.zip)
### 2. Docker
You'll need to install Docker tools locally as well. Get them here: https://docs.docker.com/install/
### 3. [Az CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)
### 4. [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) 


## 1. Create kubernetes cluster:

You can use `minikube`, `aks`, or `gke`. All of them should work as long as you have RBAC enabled and `kubectl` logged in.

For AKS you can follow directions here: https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough-portal (till the section of Connect to the Cluster)

## 2. Deploy Kore:
There are 2 ways to deploy:

#### 2.1 Using `func` (less configurable)

```bash
func kubernetes install
```
This should create the following resources
```bash
# customresourcedefinition.apiextensions.k8s.io/scaledobjects.kore.k8s.io created
# serviceaccount/kore-service-account created
# clusterrolebinding.rbac.authorization.k8s.io/kore-cluster-role-binding created
# deployment.apps/kore-deployment created
```

#### 2.2 Using `helm`, kubernetes package manager (more configurable)
1. Install [helm](https://helm.sh/docs/using_helm/)
2. Install `helm` chart
```bash
# Add helm repo
helm repo add projectkore https://projectkore.blob.core.windows.net/helm

# Update helm repo
helm repo update

# Install kore-edge chart
helm install projectkore/kore-edge --devel --set logLevel=debug
```
If you encounter an error "no available release name found" when running the helm install, delete the tiller deployment by runnning "helm reset --force" and try this from here https://github.com/helm/helm/issues/3055
```bash
kubectl create serviceaccount --namespace kube-system tiller
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
helm init --service-account tiller
```

## 3. Deploy Azure Functions container to your cluster
#### 3.1. Deploy Functions using func tooling
| Only Python and Node.js functions with the Azure Queue trigger work currently with the automatic tooling|
| --- |

You'll need:
- A working functions project with an Azure Queue trigger and `local.settings.json` pointing to the right storage account.
These are the pages for [Python](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-python)/[Node.js](https://docs.microsoft.com/en-us/azure/azure-functions/functions-reference-node)

- a `Dockerfile` for your project. You can add one to an existing project using `func init . --docker-only`
- **If** you already have a docker image built, you can do:
```bash
func kubernetes deploy --name {deployment-name} --image-name {image-name}
# or to get the deployment files add --dry-run
func kubernetes deploy --name {deployment-name} --image-name {image-name} --dry-run --output yaml
```

- **Else if** you want to build and deploy use 
```bash
func kubernetes deploy --name {deployment-name} --registry {registry-name}
# --registry should be full registry name if private. e.g: myacr.azurecr.io for ACR;
#            or your username if dockerhub. (for dockerhub make sure to login to docker using docker login first)
#  
```
#### 3.2 Deploy Function containers directly using YAML files
You can also deploy the [Function containers](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-function-linux-custom-image) directly to your k8s cluster.

kubectl apply -f <yaml file>

## 4. Remove kore

- `func` creates the deployment in a `azure-functions` namespace. You can clean up that by deleting the namespace
```bash
kubectl delete namespace azure-functions
```
- To delete Kore itself:

```bash
func kubernetes remove-kore
```

or

```bash
helm delete {release-name}
```