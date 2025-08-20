# ML Flow Commands

## Run Server
mlflow server --host 127.0.0.1 --port 5000

## Serve Model
mlflow models serve -m "runs:/<YOUR_RUN_ID>/<YOUR_MODEL_NAME>" -p 5002 --no-conda

## Build Docker & Serve Model
mlflow models build-docker -m "runs:/<YOUR_RUN_ID>/<YOUR_MODEL_NAME>" -n "<NAME_YOUR_IMAGE>"