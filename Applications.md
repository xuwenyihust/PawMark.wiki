# Notebook
<details>
<summary><b>Steps</b></summary>

</details>

# Spark Jar
<details>
<summary><b>Steps</b></summary>

* Prepare Spark Application Docker Image
  - Could prepare your own docker image
  - Or use the examples in [`examples/`](examples/)

* Prepare Input Data (If Needed)
  - GCS directory: `gs://<BUCKET_NAME>/application/`

* Deploy Spark Application on Kubernetes
  ```bash
  source bin/submit_spark_app.sh --image APP_IMAGE --name APP_NAME --main MAIN_CLASS --jar JAR_FILE
  ```
</details>