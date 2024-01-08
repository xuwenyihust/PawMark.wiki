## Summary
DataPulse supports running Jupyter notebooks with PySpark integration on Kubernetes. 

## QuickStart
### Create Notebook
Notebook is delpoyed as a Kubernetes deployment, and exposed as a Kubernetes **service** named **notebook**. 

The notebook image uses the [wenyixu101/all-spark-notebook](https://hub.docker.com/repository/docker/wenyixu101/all-spark-notebook/general).

To create a notebook, access the following service:

<img width="1390" alt="截屏2024-01-08 下午3 46 20" src="https://github.com/xuwenyihust/DataPulse/assets/7127935/c15dfcec-9dbd-49dc-ad40-5511cbefc4c7">

### Create Spark Session

Within the notebook, run the following code to automatically create a Spark session:
```python
start()
```

![image](https://github.com/xuwenyihust/DataPulse/assets/7127935/a37061e0-eb01-454f-8690-fd49551b0160)

### Access Spark UI
The Spark UI link will also be given after the Spark session is created.

![image](https://github.com/xuwenyihust/DataPulse/assets/7127935/12e8664c-6272-4e10-861a-2aa8280c8252)

### Notebook Persistence
The notebook files are persisted in GCS.

### Event Log Persistence
The event logs of notebook pyspark applications are persisted in GCS.
