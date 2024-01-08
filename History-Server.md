## Summary
Spark History Server is a web UI for completed and running Spark applications. It is useful for debugging and understanding your application.

## Deployment
History Server is deployed as a Kubernetes deployment in DataPulse, and exposed as a Kubernetes service.

The deployment is managed by Helm.

## How to Access
DataPulse is currently deployed in GKE.

You can directly go to the GKE's `Gateways, Services & Ingress` section and find the `spark-history-server` service. 

<img width="408" alt="截屏2024-01-08 下午3 24 12" src="https://github.com/xuwenyihust/DataPulse/assets/7127935/6ec3336d-9b02-440d-a71d-fd07a2dce971">

The History Server could be accessed via the service's exposed address

<img width="1919" alt="截屏2024-01-08 下午3 32 36" src="https://github.com/xuwenyihust/DataPulse/assets/7127935/1c2560f3-e4e8-4c48-bf80-86b34d59b388">

## Event Logs
Spark History Server are backed by event logs. 

The event logs are configured to be stored in **GCS**.

