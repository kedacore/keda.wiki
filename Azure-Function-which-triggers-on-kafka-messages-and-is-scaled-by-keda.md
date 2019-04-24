## 1. Deploy Kafka to your Kubernetes cluster

The sample application can be deployed to a Kubernetes cluster. We will be using [Confluent's Kafka Helm Chart](https://docs.confluent.io/current/installation/installing_cp/cp-helm-charts/docs/index.html).

Requirements to run the sample application on Kubernetes are having a cluster with at least 3 nodes, ingress and Helm installed. If you create a new AKS cluster make sure Http application routing is activated for a quick ingress solution (the deployment files are based on [Http application routing](https://docs.microsoft.com/nb-no/azure/aks/http-application-routing)).

0. Install [helm](https://helm.sh/docs/using_helm/)
1. Add confluent helm repo\
`helm repo add confluentinc https://confluentinc.github.io/cp-helm-charts/`
1. Update helm repos\
`helm repo update`
1. Ensure you have a storage class available. The sample deployment is using `default`\
`kubectl get storageClass`
1. Deploy the Confluent Kafka helm to your cluster (replace [nameOfKafkaCluster] with the name of the kafka cluster you want
```bash
helm install --name [nameOfKafkaCluster] --set cp-schema-registry.enabled=false,cp-kafka-rest.enabled=false,cp-kafka-connect.enabled=false,dataLogDirStorageClass=default,dataDirStorageClass=default,storageClass=default confluentinc/cp-helm-charts
```
5. Wait until all pods have been created (3x kafka, 3x zookeeper). It takes around 10min to be ready. To verify run:
```bash
kubectl get po
NAME                                      READY   STATUS    RESTARTS   AGE
[nameOfKafkaCluster]-cp-kafka-0                        2/2     Running   0          10m
[nameOfKafkaCluster]-cp-kafka-1                        2/2     Running   0          5m54s
[nameOfKafkaCluster]-cp-kafka-2                        2/2     Running   0          5m17s
[nameOfKafkaCluster]-cp-ksql-server-64b6b54b86-rfdnh   2/2     Running   6          10m
[nameOfKafkaCluster]-cp-zookeeper-0                    2/2     Running   0          10m
[nameOfKafkaCluster]-cp-zookeeper-1                    2/2     Running   0          9m9s
[nameOfKafkaCluster]-cp-zookeeper-2                    2/2     Running   0          8m16s
```
## 2. Set up Keda on your cluster
Follow the instructions from here: https://github.com/kedacore/keda/wiki/Deploying-keda-with-helm

## 3. Deploy your function app to the Kubernetes cluster

## Test