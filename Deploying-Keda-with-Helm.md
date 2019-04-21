1. Install [Helm](https://helm.sh/docs/using_helm/)
2. Init Helm
<details>

If you encounter an error **"no available release name found"** when running the helm install, delete the tiller deployment by runnning `helm reset --force` and try this from here [helm/helm#3055](https://github.com/helm/helm/issues/3055) 

```bash
kubectl create serviceaccount --namespace kube-system tiller
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
helm init --service-account tiller
```

</details>

2. Install `Helm` chart
```bash
# Add Helm repo
helm repo add projectkore https://projectkore.blob.core.windows.net/helm

# Update Helm repo
helm repo update

# Install kore-edge chart
helm install projectkore/kore-edge --devel --set logLevel=debug
```
