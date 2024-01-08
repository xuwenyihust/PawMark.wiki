# Steps
## Step1: Setup Configuration
```bash
cp bin/env_template.yaml bin/env.yaml
```
# Spark Jar

## Step1: Setup Configuration
```bash
cp bin/env_template.yaml bin/env.yaml
```
Fill in the `env.yaml` file with your own configurations.

## Step2: Create a Kubernetes cluster on GCP
```bash
source bin/setup.sh
```

## Step3: Prepare Spark Application Docker Image
- Could prepare your own docker image
- Or use the examples in [`examples/`](examples/)

## Step4: Prepare Input Data (If Needed)
- GCS directory: `gs://<BUCKET_NAME>/application/`

## Step5: Deploy Spark Application on Kubernetes
```bash
source bin/submit_spark_app.sh --image APP_IMAGE --name APP_NAME --main MAIN_CLASS --jar JAR_FILE
```