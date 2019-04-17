### Supported Triggers:
- [Azure Storage Queues]()
- [RabbitMQ Queues]()
- [Kafka topics]()

#### Azure StorageQueues:

Example: [`azurequeue_scaledobject.yaml`](https://github.com/Azure/Kore/blob/master/examples/azurequeue_scaledobject.yaml)

```yaml
  triggers:
  - type: azure-queue
    name: 
    metadata:
      queueName: functionsqueue
      queueLength: 5
```


#### RabitMQ Queues:

Example: [`rabbitmq_scaledobject.yaml`](https://github.com/Azure/Kore/blob/master/examples/rabbitmq_scaledobject.yaml)

```yaml
  triggers:
  - type: rabbitMQ
    name:
    metadata:
      host: amqp://guest:guest@rabbitmq.svc:5672/
      queueLength: 20
      queueName: testqueue
```

#### Kafka Topics:

Example: [`kafka_scaledobject.yaml`](https://github.com/Azure/Kore/blob/master/examples/kafka_scaledobject.yaml)

```yaml
  - type: kafka
    metadata:
      brokers: kafka.svc:9092 
      groupName: my-group
      topicName: test-topic
```