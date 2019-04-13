## Prerequisites

- Download the cli for your platform
    - [windows](https://ahmelsayed.blob.core.windows.net/public/k8s/Azure.Functions.Cli.win-x64.2.6.35.zip)
    - [osx](https://ahmelsayed.blob.core.windows.net/public/k8s/Azure.Functions.Cli.osx-x64.2.6.35.zip)
    - [linux](https://ahmelsayed.blob.core.windows.net/public/k8s/Azure.Functions.Cli.linux-x64.2.6.35.zip)
- **For OSX and Linux**: Make sure to run
```bash
chmod +x ./func
chmod +x ./certgen/certgen
```
- kubectl logged into a kubernetes cluster.

## Deploy Kore and Osiris

```bash
func kubernetes install --namespace {a namespace} # --dry-run will print the deployment yaml
```

## Deploy a functions project
```bash
mkdir proj && cd proj
func init . --docker --worker-runtime dotnet
func new # Supported triggers for autoscaling are Http and Azure Queues
# make sure to put the connection string for your queue function in local.settings.json
func kubernetes deploy --name {deployment-name} --registry {dockerhub-alias or private registry} --namespace {namespace}
# Other options --polling-interval {default is 30} --cooldown-period {default is 300}
# for help `func kubernetes`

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
install  Install Kore (non-http scale to zero) and Osiris (http scale to zero) in the kubernetes cluster from kubectl config
    --namespace Kubernetes namespace to deploy to. Default: default
    --kore-only Install Kore only. By default both kore (non-http scale to zero) and osiris (http scale to zero) are in
                stalled
    --dry-run   Show the deployment template

deploy
    --name             The name used for the deployment and other artifacts in kubernetes
    --image-name       Image to use for the pod deployment and to read functions from
    --registry         When set, a docker build is run and an image is pused to that registry/name. This is mutually ex
                       clusive with --image-name. For docker hub, use username.
    --namespace        Kubernetes namespace to deploy to. Default: default
    --pull-secret      The secret holding a private registry credentials
    --polling-interval The polling interval for checking non-http triggers. Default: 30 (seconds)
    --cooldown-period  The cooldown period for the deployment before scaling back to 0 after all triggers are no longer
                        active. Default: 300 (seconds)
    --secrets-name     The name of a secrets collection to use in the deployment instead of generating one based on loc
                       al.settings.json
    --config-map-name  The name of a config map to use in the deployment
    --no-docker        with --image-name, the core-tools will inspect the functions inside the image. This will require
                        mounting the image filesystem. Passing --no-docker uses current directory for functions.
    --use-config-map   local.settings.json will be creates as Secret/V1 object. This will create is as a ConfigMap inst
                       ead.
    --dry-run          Show the deployment template
```