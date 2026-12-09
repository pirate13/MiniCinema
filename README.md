# MiniCinema API

A simple REST API for managing movies using FastAPI and PostgreSQL.
The project also includes Kubernetes deployment and an MLOps pipeline
for movie rating prediction.

## Technologies

- Python 3.12
- FastAPI
- PostgreSQL 16
- Docker Compose
- Kubernetes
- Minikube
- Kubeflow Pipelines
- Pandas
- Scikit-learn
- Random Forest

## Run

```bash
bash scripts/deploy.sh
```

API documentation: http://localhost:8000/docs

## Tests

```bash
bash scripts/check.sh
bash scripts/persistence-check.sh
```

## Kubernetes

The application can also run in a local Kubernetes cluster using Minikube.

### Deployment

```bash
minikube start --driver=docker

docker build -t minicinema-api:lab2 .
minikube image load minicinema-api:lab2

kubectl apply -f kubernetes/pod.yaml
kubectl apply -f kubernetes/postgres.yaml
kubectl apply -f kubernetes/api.yaml
```

### Shared volume check

```bash
kubectl logs shared-logs -c reader --tail=10
```

### Check

```bash
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get pvc
kubectl get pv
```

### Resource monitoring

```bash
minikube addons enable metrics-server
kubectl top pods
```

### API access

```bash
kubectl port-forward service/minicinema-api 8001:8000
```

API documentation: http://localhost:8001/docs

## MLOps / Kubeflow Pipelines

The project includes an ML pipeline for predicting movie ratings
based on genre, release year and duration.

### Pipeline components

- prepare_data: Generate synthetic movie data.
- train_model: Train a Random Forest regression model.
- evaluate_model: Calculate the Mean Absolute Error (MAE).
- predict_rating: Predict the rating of a new movie.

### Kubeflow installation

```bash
minikube start --driver=docker

kubectl apply -k "github.com/kubeflow/pipelines/manifests/kustomize/cluster-scoped-resources?ref=2.18.0"

kubectl apply -k "github.com/kubeflow/pipelines/manifests/kustomize/env/platform-agnostic?ref=2.18.0"
```

### Compile pipeline

```bash
source .venv/bin/activate
pip install kfp==2.18.0

python mlops/pipeline.py
```

Generated file: `mlops/movie_rating_pipeline.yaml`

### Kubeflow UI

```bash
kubectl port-forward -n kubeflow svc/ml-pipeline-ui 8080:80
```

Kubeflow dashboard: http://localhost:8080

### Run pipeline

1. Open the Kubeflow UI.
2. Upload `mlops/movie_rating_pipeline.yaml`.
3. Create a One-off run.
4. Set the input parameters.
5. Start the pipeline.

### Check

```bash
kubectl get deployments -n kubeflow
kubectl get pods -n kubeflow
kubectl get workflows -n kubeflow
```

### Component logs

```bash
kubectl get pods -n kubeflow | grep system-container-impl
kubectl logs -n kubeflow <pod-name> -c main
```

### Example results

- Dataset: 100 synthetic movies
- Training samples: 80
- Testing samples: 20
- Algorithm: RandomForestRegressor
- MAE: 0.548
- Input: Sci-Fi, 2024, 130 minutes
- Predicted rating: 6.41/10
- Workflow status: Succeeded
