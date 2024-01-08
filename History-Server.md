## Summary
Spark History Server is a web UI for completed and running Spark applications. It is useful for debugging and understanding your application.

## Deployment
History Server is deployed as a Kubernetes deployment in DataPulse, and exposed as a Kubernetes service.

The deployment is managed by Helm.

## How to Access
DataPulse is currently deployed in GKE.

To access the History Server, you can directly go to the GKE's `Gateways, Services & Ingress` section and find the `spark-history-server` service. 

[![Alt text](https://github.com/xuwenyihust/DataPulse/assets/images/spark-history-server.png)](https://github.com/xuwenyihust/DataPulse/assets/7)

## Event Logs


