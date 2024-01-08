## Summary
DataPulse supports running Jupyter notebooks with PySpark integration on Kubernetes. 

## QuickStart
### Create Notebook
Notebook is delpoyed as a Kubernetes deployment, and exposed as a Kubernetes **service**. 

The notebook image uses the [wenyixu101/all-spark-notebook](https://hub.docker.com/repository/docker/wenyixu101/all-spark-notebook/general).

To create a notebook, access the following service:

![Alt text](<截屏2024-01-08 下午3.46.20.png>)

Within the notebook, run the following code to automatically create a Spark session:
```python
start()
```



### Create Spark Session

### Check Spark UI

### Notebook Persistence


### Event Log Persistence

