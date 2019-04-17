## ScaledObject

[`types.go`](https://github.com/Azure/Kore/blob/master/pkg/apis/kore/v1alpha1/types.go)

```yaml
apiVersion: kore.k8s.io/v1alpha1
kind: ScaledObject
metadata:
  name: {scaled-object-name}
spec:
  scaleTargetRef:
    deploymentName: {deployment-name} # must be in the same namespace
  pollingInterval: 30  # Optional. Default: 30 seconds
  cooldownPeriod:  300  # Optional. Default: 300 seconds
  minReplicaCount: 0   # Optional. Default: 0
  maxReplicaCount: 100 # Optional. Default: 100
  triggers:
  # {list of triggers to activate the deployment}
```

## Supported Triggers:
- [Azure Storage Queues](https://github.com/Azure/Kore/wiki/ScaledObject-spec#azure-storagequeues)
- [RabbitMQ Queues](https://github.com/Azure/Kore/wiki/ScaledObject-spec#rabitmq-queues)
- [Kafka topics](https://github.com/Azure/Kore/wiki/ScaledObject-spec#kafka-topics)

#### Azure StorageQueues:

Example: [`examples/azurequeue_scaledobject.yaml`](https://github.com/Azure/Kore/blob/master/examples/azurequeue_scaledobject.yaml)

```yaml
  triggers:
  - type: azure-queue
    name: 
    metadata:
      queueName: functionsqueue
      queueLength: 5 # Optional. Queue length target for HPA. Default: 5 messages
```


#### RabitMQ Queues:

Example: [`examples/rabbitmq_scaledobject.yaml`](https://github.com/Azure/Kore/blob/master/examples/rabbitmq_scaledobject.yaml)

```yaml
  triggers:
  - type: rabbitMQ
    name:
    metadata:
      host: amqp://guest:guest@rabbitmq.svc:5672/
      queueLength: 20 # Optional. Queue length target for HPA. Default: 20 messages
      queueName: testqueue
```

#### Kafka Topics:

Example: [`examples/kafka_scaledobject.yaml`](https://github.com/Azure/Kore/blob/master/examples/kafka_scaledobject.yaml)

```yaml
  - type: kafka
    metadata:
      brokers: kafka.svc:9092 
      groupName: my-group
      topicName: test-topic
```