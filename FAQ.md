* What is **KEDA** and why is it useful? 

**KEDA** stands for **K**ubernetes **E**vent **D**riven **A**uto-Scaler. It is built to be able to activate a Kubernetes deployment (i.e. no pods to a single pod) and subsequently to more pods based on events from various event sources.

* What are the prerequisites for using KEDA?

KEDA is designed to be run on any vanilla Kubernetes cluster. It uses a CRD and needs a Metric Server so you will have to use a Kubernetes version which supports these. Any Kubernetes cluster > 1.12 have been tested and should work.

* Does KEDA depend on any Azure service?

No, KEDA only takes a dependency on vanilla Kubernetes constructs and can run on any Kubernetes cluster whether in OpenShift, AKS, GKE, EKS or your own.

* Does KEDA only work with Azure Functions?

No, KEDA can scale up/down any container that you specify in your deployment. There has however been work done in the [Azure Function tooling](https://github.com/Azure/azure-functions-core-tools#getting-started-on-kubernetes) to make it easy to install an Azure Function container.

* Why should we use KEDA if we are already use Azure Functions in Azure?

* What are the Scalers/event sources that it can scale on available right now?

This is the current list. It is constantly expanding and the latest can be found [here](https://github.com/kedacore/keda#event-sources-and-scalers)
_* AWS CloudWatch_
_* AWS Simple Queue Service_
_* Azure Event Hub_
_* Azure Service Bus Queues and Topics_
_* Azure Storage Queues_
_* GCP PubSub_
_* Kafka_
_* Liiklus_
_* Prometheus_
_* RabbitMQ_
_* Redis Lists_

* How do I add a new Scaler?
[TODO]

* Where can I get to the code for the Scalers?

All scalers have their code [here](https://github.com/kedacore/keda/tree/master/pkg/scalers)
