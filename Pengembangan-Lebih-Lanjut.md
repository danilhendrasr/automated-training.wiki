## [MLflow tracking server](https://github.com/danilhendrasr/automated-training/tree/restructure-project/apps/mlflow-tracking-server)
Run tracking server seperti [scenario 4](https://mlflow.org/docs/latest/tracking.html#scenario-4-mlflow-with-remote-tracking-server-backend-and-artifact-stores)
```
docker run \

```

## [MLflow Training server](https://github.com/danilhendrasr/automated-training/tree/restructure-project/apps/mlflow-retraining-server)

How to run this app
1. Clone the repo and then open this folder.
2. Create `.env` file or rename `.env.example` to `.env` then update the file. 
`MLFLOW_TRACKING_URI` points to MLflow tracking server, `AZURE_STORAGE_ACCESS_KEY` untuk blob storage, dan `webhook_url` adalah URL webhook discord
```
MLFLOW_TRACKING_URI=""
AZURE_STORAGE_ACCESS_KEY=""
webhook_url=""
```
3. Build docker image.
```
docker build -t http-mlflow-training-image .
```
4. Run container from that image.
```
docker run \
    -it \
    -p 5005:5005\
    -v /var/run/docker.sock:/var/run/docker.sock \
    --rm \
    --name HTTP-MLflow-trainig \
    http-mlflow-training-image \
    uvicorn main:app --host 0.0.0.0 --port 5005
```
5. `MLflow Training server` container will run at port `5005`