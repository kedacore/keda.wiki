# Keda on OCP4 Tutorial

## Prerequisites

- A running OCP4 cluster
- `oc` and `kubectl` pointing to that cluster (can be achieved via `oc login` or setting `KUBECONFIG` accordingly)
- A Dockerhub account and `docker` being logged into that account to be able to push images.

## Install Keda

Install keda using the following command using the `func` CLI:

```
func kubernetes install --keda-only --namespace keda
```

The output should look like this:

```bash
$ func kubernetes install --keda-only --namespace keda
namespace/keda created
customresourcedefinition.apiextensions.k8s.io/scaledobjects.keda.k8s.io created
secret/keda-docker-auth created
serviceaccount/keda created
clusterrolebinding.rbac.authorization.k8s.io/keda created
clusterrolebinding.rbac.authorization.k8s.io/keda-hpa-role-binding created
service/keda created
deployment.apps/keda created
apiservice.apiregistration.k8s.io/v1beta1.custom.metrics.k8s.io created
apiservice.apiregistration.k8s.io/v1beta1.external.metrics.k8s.io created
```

`oc -n keda get pods` should now show the keda controller being deployed.

```bash
$ oc -n keda get pods
NAME                    READY     STATUS    RESTARTS   AGE
keda-5f5674b499-n6snr   1/1       Running   0          93s
```

## Install Kafka using the Strimzi operator

Follow the [install instructions for the Strimzi Kafka operator](https://operatorhub.io/operator/stable/strimzi-cluster-operator.v0.11.1) on OperatorHub.io. Alternatively, in your OCP4 UI, head to *Catalog*/*OperatorHub* and search for the **Strimzi Kafka** operator. Install it.

Create your Kafka instance by applying the following YAML. These are the default settings of creating a Kafka instance via the UI. You can create it there as well via **Catalog**/**Installed Operators**/**Strimzi Kafka** and navigating to the *Create new* button on the Kafka resource.

```yaml
apiVersion: kafka.strimzi.io/v1alpha1
kind: Kafka
metadata:
  name: my-cluster
  namespace: openshift-operators
spec:
  kafka:
    version: 2.1.0
    replicas: 3
    listeners:
      plain: {}
      tls: {}
    config:
      offsets.topic.replication.factor: 3
      transaction.state.log.replication.factor: 3
      transaction.state.log.min.isr: 2
    storage:
      type: ephemeral
  zookeeper:
    replicas: 3
    storage:
      type: ephemeral
  entityOperator:
    topicOperator: {}
    userOperator: {}
```

You should now see Kafka pods appearing in the `openshift-operators` namespace.

```bash
$ oc -n openshift-operators get pods
NAME                                          READY     STATUS    RESTARTS   AGE
my-cluster-entity-operator-55c4676687-5qrvt   3/3       Running   0          5m27s
my-cluster-kafka-0                            2/2       Running   0          6m8s
my-cluster-kafka-1                            2/2       Running   0          6m8s
my-cluster-kafka-2                            2/2       Running   0          6m8s
my-cluster-zookeeper-0                        2/2       Running   0          6m59s
my-cluster-zookeeper-1                        2/2       Running   0          6m59s
my-cluster-zookeeper-2                        2/2       Running   0          6m59s
strimzi-cluster-operator-66d7bd49f8-qlmbx     1/1       Running   0          11m
```

And then create a topic `my-topic` by applying the following YAML. Note the connections being made to the cluster we created above via the `strimzi.io/cluster` label. These are the default settings of creating a Kafka topic via the UI. You can create it there as well via **Catalog**/**Installed Operators**/**Strimzi Kafka** and navigating to the *Create new* button on the Kafka Topic resource.

```yaml
apiVersion: kafka.strimzi.io/v1alpha1
kind: KafkaTopic
metadata:
  name: my-topic
  labels:
    strimzi.io/cluster: my-cluster
  namespace: openshift-operators
spec:
  partitions: 10
  replicas: 3
  config:
    retention.ms: 604800000
    segment.bytes: 1073741824
```

To be able to play with this Kafka instance later, install a Kafka client into the cluster by applying `client.yaml`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: kafka-client
  namespace: default
spec:
  containers:
  - name: kafka-client
    image: confluentinc/cp-kafka:5.2.1
    command:
      - sh
      - -c
      - "exec tail -f /dev/null"
```

## `func` CLI based

First, initialize your function project using `func init MyFunction --docker --worker-runtime dotnet`. In that directory, create a new file called `MyFunction.cs` with the following contents:

```csharp
using System;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Host;
using Microsoft.Extensions.Logging;
using Microsoft.Azure.WebJobs.Extensions.Kafka;

namespace MyFunction
{
    public static class MyFunction
    {
        [FunctionName("MyFunction")]
        public static void Run([KafkaTrigger("my-cluster-kafka-brokers.openshift-operators:9092", "my-topic", ConsumerGroup = "my-group")] KafkaEventData[] kafkaEvents, ILogger logger)
        {
            foreach (var kafkaEvent in kafkaEvents)
                logger.LogInformation(kafkaEvent.Value.ToString());
        }
    }
}
```

Note the references to the kafka cluster and the topic that were created earlier.

To be able to actually compile this, we need to add support for the experimental Kafka trigger to our project. Modify `MyFunction.csproj` and add the following line below the `PackageReference` including the Functions SDK.

```xml
<PackageReference Include="Microsoft.Azure.WebJobs.Extensions.Kafka" Version="1.0.0-alpha" />
```

The whole file should look similar to this:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netcoreapp2.1</TargetFramework>
    <AzureFunctionsVersion>v2</AzureFunctionsVersion>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.NET.Sdk.Functions" Version="1.0.24" />
    <PackageReference Include="Microsoft.Azure.WebJobs.Extensions.Kafka" Version="1.0.0-alpha" />
  </ItemGroup>
  <ItemGroup>
    <None Update="host.json">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
    <None Update="local.settings.json">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
      <CopyToPublishDirectory>Never</CopyToPublishDirectory>
    </None>
  </ItemGroup>
</Project>
```

Now you're all set. Deploy the application using `func kubernetes deploy --name "myfunction" --registry $DOCKER_HUB_ID`. Observe how your application is built, pushed and then deployed to the OCP cluster.

Since there is no traffic on the Kafka topic the function's pods might not even spawn or may be torn down immediately. That's the scale to zero aspect of Keda. To make the pods appear, we need to generate some load on the given Kafka topic.

```
oc exec kafka-client -- sh -c 'echo "test\ntest\ntest\ntest\ntest\ntest" | kafka-console-producer --broker-list my-cluster-kafka-brokers.openshift-operators:9092 --topic my-topic'
```

This will generate 6 messages with the body "test" on the topic. You can now observe the pod appearing and handling that load.

TBD: Scale up. Handling the messages (should be observable in logs).


## Manual test

First execute `oc apply -f deployment.yaml`, it's a simple deployment doing nothing but acting as our pod scaleup/scaledown showcase.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-kubernetes
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hello-kubernetes
  template:
    metadata:
      labels:
        deploymentName: hello-kubernetes
        app: hello-kubernetes
    spec:
      containers:
      - name: hello-kubernetes
        image: paulbouwer/hello-kubernetes:1.5
        ports:
        - containerPort: 8080
```

Then apply the `ScaleObject`, the resource telling Keda how to behave with regards to scaling the application: `oc apply -f object.yaml`

```yaml
apiVersion: keda.k8s.io/v1alpha1
kind: ScaledObject
metadata:
  name: kafka-scaledobject
  namespace: default
  labels:
    deploymentName: hello-kubernetes
spec:
  scaleTargetRef:
    deploymentName: hello-kubernetes
  pollingInterval: 30
  triggers:
  - type: kafka
    metadata:
      brokers: my-cluster-kafka-brokers.openshift-operators:9092
      consumerGroup: my-group # Make sure that this consumer group name is the same one as the one that is consuming topics
      topic: my-topic
      lagThreshold: "5"
```

After applying these, you will see two pods appear, one for the deployment and one containing the Kafka client:

```bash
oc get pods
NAME                                READY     STATUS    RESTARTS   AGE
hello-kubernetes-68bd79b84c-cwnl2   1/1       Running   0          21s
kafka-client                        1/1       Running   0          21m
```

If we wait for a while, the `hello-kubernetes` pod will disappear due to the lack of messages in Kafka. That's the scale-to-zero capability of Keda. To scale our pods up and out we will produce some load in our Kafka topic. Note that the app itself does not consume this load so it's just used to show how autoscaling works in principle.

The following commands produces 6 messages with the content "test" to *my-topic*.

```
oc exec kafka-client -- sh -c 'echo "test\ntest\ntest\ntest\ntest\ntest" | kafka-console-producer --broker-list my-cluster-kafka-brokers.openshift-operators:9092 --topic my-topic'
```

You will see pods appear and eventually even scale to 2 pods (because the ScaleObject has a `lagThreshold` of 5). If we execute this command again, we get 3 pods (12 message in total and a threshold of 5).

Now let's consume 5 messages again:

```
oc exec kafka-client -- kafka-console-consumer --bootstrap-server my-cluster-kafka-bootstrap.openshift-operators:9092 --topic my-topic --from-beginning --group my-group --max-messages 5
```

After a while (5 minutes by default) the pods will scale back down to just 2 remaining ones. Consuming all messages from the topic will result in all pods disappearing, scaling the deployment to zero again.

```
oc exec kafka-client -- kafka-console-consumer --bootstrap-server my-cluster-kafka-bootstrap.openshift-operators:9092 --topic my-topic --from-beginning --group my-group --max-messages 7
```