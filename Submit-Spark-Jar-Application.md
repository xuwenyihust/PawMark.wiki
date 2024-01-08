#### Step1: Setup Configuration
Same as above.

#### Step2: Create a Kubernetes cluster on GCP
Same as above.

#### Step3: Prepare Spark Application Docker Image
- Could prepare your own docker image
- Or use the examples in [`examples/`](examples/)

#### Step4: Prepare Input Data (If Needed)
- GCS directory: `gs://<BUCKET_NAME>/application/`

#### Step5: Deploy Spark Application on Kubernetes
```bash
source bin/submit_spark_app.sh --image APP_IMAGE --name APP_NAME --main MAIN_CLASS --jar JAR_FILE
```