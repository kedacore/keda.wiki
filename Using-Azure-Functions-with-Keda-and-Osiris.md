## Prerequisites

- Download the cli for your platform
    - [windows](https://ahmelsayed.blob.core.windows.net/public/k8s/Azure.Functions.Cli.win-x64.2.7.45.zip)
    - [osx](https://ahmelsayed.blob.core.windows.net/public/k8s/Azure.Functions.Cli.osx-x64.2.7.45.zip)
    - [linux](https://ahmelsayed.blob.core.windows.net/public/k8s/Azure.Functions.Cli.linux-x64.2.7.45.zip)
- **For OSX and Linux**: Make sure to run
```bash
chmod +x ./func
```
- kubectl logged into a kubernetes cluster.

## Deploy Keda and Osiris

```bash
func kubernetes install --namespace {a namespace}
# --dry-run will print the deployment yaml
```

## Deploy a functions project

```bash
mkdir proj && cd proj
func init . --docker

func new # Supported triggers for autoscaling are Http and Azure Queues

# make sure to put the connection string for your queue function in local.settings.json

func kubernetes deploy \
    --name {deployment-name} \
    --namespace {namespace} \ # Optional. Default: 'default'
    --registry {dockerhub-alias or private registry}
```

This will create 2 deployments `{deployment-name}` and `{deployment-name}-http`, where `{deployment-name}` is for non-http functions, and `{deployment-name}-http` is for httpTrigger functions. 

```bash
kubectl get services --namespace {namespace}
```

use the service ip for invoking HttpTrigger functions

#### help

```bash
Usage: func kubernetes [context] <action> [-/--options]

Actions:
install  Install Keda (non-http scale to zero) and Osiris (http scale to zero) in 
         the kubernetes cluster from kubectl config
    --namespace Kubernetes namespace to deploy to. Default: default
    --keda-only Install Keda only. By default both keda (non-http scale to zero) and
                 osiris (http scale to zero) are installed
    --dry-run   Show the deployment template

deploy
    --name             The name used for the deployment and other artifacts in kuber
                       netes
    --image-name       Image to use for the pod deployment and to read functions from
    --registry         When set, a docker build is run and an image is pused to that
                        registry/name. This is mutually exclusive with --image-name.
                        For docker hub, use username.
    --namespace        Kubernetes namespace to deploy to. Default: default
    --pull-secret      The secret holding a private registry credentials
    --polling-interval The polling interval for checking non-http triggers. Default:
                        30 (seconds)
    --cooldown-period  The cooldown period for the deployment before scaling back to
                        0 after all triggers are no longer active. Default: 300 (sec
                       onds)
    --secrets-name     The name of a secrets collection to use in the deployment ins
                       tead of generating one based on local.settings.json
    --config-map-name  The name of a config map to use in the deployment
    --service-type     Kubernetes Service Type for the http enabled deployment.
                       Default LoadBalancer  Valid options: ClusterIP, NodePort,
                       LoadBalancer
    --no-docker        with --image-name, the core-tools will inspect the functions
                       inside the image. This will require mounting the image filesy
                       stem. Passing --no-docker uses current directory for function
                       s.
    --use-config-map   local.settings.json will be creates as Secret/V1 object. This
                        will create is as a ConfigMap instead.
    --dry-run          Show the deployment template
```