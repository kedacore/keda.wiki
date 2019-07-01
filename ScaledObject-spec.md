## ScaledObject

[`types.go`](https://github.com/kedacore/keda/blob/master/pkg/apis/keda/v1alpha1/types.go)

```yaml
apiVersion: keda.k8s.io/v1alpha1
kind: ScaledObject
metadata:
  name: {scaled-object-name}
  labels:
    deploymentName: {deployment-name} # must be in the same namespace as the ScaledObject
spec:
  scaleTargetRef:
    deploymentName: {deployment-name} # must be in the same namespace as the ScaledObject
    containerName: azure-functions-container  #Optional. Default: deployment.spec.template.spec.containers[0]
  pollingInterval: 30  # Optional. Default: 30 seconds
  cooldownPeriod:  300 # Optional. Default: 300 seconds
  minReplicaCount: 0   # Optional. Default: 0
  maxReplicaCount: 100 # Optional. Default: 100
  triggers:
  # {list of triggers to activate the deployment}
```
### Details:

```yaml
  scaleTargetRef:
    deploymentName: {deployment-name} # must be in the same namespace
    containerName: azure-functions-container  #Optional. Default: deployment.spec.template.spec.containers[0]
```
The name of the deployment this scaledObject is for. This is the deployment keda will scale up and setup an HPA for based on the triggers defined in `triggers:`. Make sure to include the deployment name in the label as well, otherwise the metrics provider will not be able to query the metrics for the scaled object and 1-n scale will be broken.

**Assumptions:** `deploymentName` is in the same namespace as the scaledObject

***

```yaml
  pollingInterval: 30  # Optional. Default: 30 seconds
```
This is the interval to check each trigger on. By default Keda will check each trigger source on every ScaledObject every 30 seconds.

**Example:** in a queue scenario, keda will check the queueLength every `pollingInterval`, and scale the deployment up or down accordingly.

***

```yaml
  cooldownPeriod:  300 # Optional. Default: 300 seconds
```

The period to wait after the last trigger reported active before scaling the deployment back to 0. By default it's 5 minutes (300 seconds)

**Example:** wait 5 minutes after the last time keda checked the queue and it was empty. (this is obviously dependent on `pollingInterval`)

***

```yaml
  minReplicaCount: 0   # Optional. Default: 0
```

Minimum number of replicas keda will scale the deployment down to. By default it's scale to zero, but you can use it with some other value as well. Keda will not enforce that value, meaning you can manually scale the deployment to 0 and keda will not scale it back up. However, when keda itself is scaling the deployment it will respect the value set there.

***

```yaml
  maxReplicaCount: 100 # Optional. Default: 100
```

This setting is passed to the HPA definition that keda will create for a given deployment.

## Supported Triggers:
- [RabbitMQ Queues](#rabbitmq-queues)
- [Kafka topics](#kafka-topics)
- [Azure Storage Queues](#azure-storage-queues)
- [Azure Service Bus Queues](#azure-service-bus-queues)
- [Azure Service Bus Topics](#azure-service-bus-topics)

#### RabbitMQ Queues:

Example: [`examples/rabbitmq_scaledobject.yaml`](https://github.com/kedacore/keda/blob/master/examples/rabbitmq_scaledobject.yaml)

```yaml
  triggers:
  - type: rabbitmq
    metadata:
      host: amqp://guest:guest@rabbitmq.svc:5672/
      queueLength: '20' # Optional. Queue length target for HPA. Default: 20 messages
      queueName: testqueue
```

#### Kafka Topics:

Example: [`examples/kafka_scaledobject.yaml`](https://github.com/kedacore/keda/blob/master/examples/kafka_scaledobject.yaml)

```yaml
  triggers:
  - type: kafka
    metadata:
      brokerList: kafka.svc:9092
      consumerGroup: my-group
      topic: test-topic
      lagThreshold: '5' # Optional. How much the stream is lagging on the current consumer group
```

#### Azure Storage Queues:

Example: [`examples/azurequeue_scaledobject.yaml`](https://github.com/kedacore/keda/blob/master/examples/azurequeue_scaledobject.yaml)

```yaml
  triggers:
  - type: azure-queue
    metadata:
      queueName: functionsqueue
      queueLength: '5' # Optional. Queue length target for HPA. Default: 5 messages
      connection: STORAGE_CONNECTIONSTRING_ENV_NAME
```

The "connection" value is the name of the environment variable your deployment uses to get the connection string. Usually resolved from a `Secret V1` or a `ConfigMap V1` collections. `env` and `envFrom` are both supported.

#### Azure Service Bus Queues

Example: [`examples/azureservicebus_scaledobject.yaml`](https://github.com/kedacore/keda/blob/master/examples/azureservicebusqueue_scaledobject.yaml)


```yaml
  triggers:
  - type: azure-servicebus
    metadata:
      queueName: functions-sbqueue
      connection: SERVICEBUS_CONNECTIONSTRING_ENV_NAME # This must be a connection string for a queue itself, and not a namespace level (e.g. RootAccessPolicy) connection string [#215](https://github.com/kedacore/keda/issues/215)
      queueLength: '5' # Optional. Subscription length target for HPA. Default: 5 messages
```

The "connection" value is the name of the environment variable your deployment uses to get the connection string. Usually resolved from a `Secret V1` or a `ConfigMap V1` collections. `env` and `envFrom` are both supported.

#### Azure Service Bus Topics

Example: [`examples/azureservicebus_scaledobject.yaml`](https://github.com/kedacore/keda/blob/master/examples/azureservicebusqueue_scaledobject.yaml)


```yaml
  triggers:
  - type: azure-servicebus
    metadata:
      topicName: functions-sbtopic
      subscriptionName: sbtopic-sub1
      connection: SERVICEBUS_CONNECTIONSTRING_ENV_NAME # This must be a connection string for a queue itself, and not a namespace level (e.g. RootAccessPolicy) connection string [#215](https://github.com/kedacore/keda/issues/215)
      queueLength: '5' # Optional. Subscription length target for HPA. Default: 5 messages
```

The "connection" value is the name of the environment variable your deployment uses to get the connection string. Usually resolved from a `Secret V1` or a `ConfigMap V1` collections. `env` and `envFrom` are both supported.

#### Azure Event Hub:

Example: [`examples/azureeventhub_scaledobject.yaml`](https://github.com/kedacore/keda/blob/master/examples/azureeventhub_scaledobject.yaml)

```yaml
  triggers:
  - type: azure-eventhub
    metadata:
      connection: EVENTHUB_CONNECTIONSTRING_ENV_NAME # Connection string for Event Hub namespace
      storageConnection: STORAGE_CONNECTIONSTRING_ENV_NAME # Connection string for account used to store checkpoint. As of now the Event Hub scaler only reads from Azure Blob Storage. 
      consumerGroup: $Default # Optional. Consumer group of event hub consumer. Default: $Default
      unprocessedEventThreshold: '64' # Optional. Target number of unprocessed events across all partitions in Event Hub for HPA. Default: 64 events.
```

The "connection" value is the name of the environment variable your deployment uses to get the Event Hub connection string; "storageConnection" is the name of the environment variable your deployment uses to get the Storage connection string.  Usually resolved from a `Secret V1` or a `ConfigMap V1` collections. `env` and `envFrom` are both supported. 