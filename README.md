# ACIT3495 - Project 2: Kubernetes Deployment

Microservices system from Project 1 deployed on Kubernetes (GKE) with Horizontal Pod Autoscaling.

## Prerequisites

- Google Cloud account with GKE cluster running
- `kubectl` connected to your cluster
- Docker images pushed to Docker Hub

## Setup Commands

### 1. Connect to your GKE cluster
```bash
gcloud container clusters get-credentials acit3495-cluster --region us-central1 --project <your-project-id>
```

### 2. Clone this repository
```bash
git clone https://github.com/<your-username>/acit3495-k8s.git
cd acit3495-k8s
```

### 3. Create the namespace
```bash
kubectl create namespace acit3495
```

### 4. Apply all Kubernetes manifests
```bash
kubectl apply -f k8s/mysql.yaml
kubectl apply -f k8s/mongo.yaml
kubectl apply -f k8s/auth.yaml
kubectl apply -f k8s/data-entry.yaml
kubectl apply -f k8s/show-results.yaml
kubectl apply -f k8s/analytics.yaml
kubectl apply -f k8s/hpa.yaml
```

### 5. Initialize the MySQL table
```bash
kubectl exec -n acit3495 deployment/mysql-db -- mysql -uroot -ppassword -e \
  "CREATE TABLE IF NOT EXISTS data_collection.readings (id INT AUTO_INCREMENT PRIMARY KEY, value FLOAT);"
```

### 6. Get external IPs
```bash
kubectl get services -n acit3495
```

## Services

| Service | Type | Port | Description |
|---------|------|------|-------------|
| auth-service | ClusterIP | 5001 | Validates user credentials |
| data-entry | LoadBalancer | 3000 | Data collection web app |
| show-results | LoadBalancer | 3001 | Analytics dashboard |
| analytics-service | Internal | — | Polls MySQL, writes to MongoDB |
| mysql-db | ClusterIP | 3306 | Raw data storage |
| mongo-db | ClusterIP | 27017 | Analytics results storage |

## Horizontal Pod Autoscaler

The HPA is configured on the `data-entry` deployment:
- **Min replicas:** 1
- **Max replicas:** 5
- **CPU threshold:** 50%

Monitor scaling in real time:
```bash
kubectl get hpa -n acit3495 -w
```

## Docker Hub Images

- `khumba23/auth-service`
- `khumba23/data-entry`
- `khumba23/show-results`
- `khumba23/analytics-service`
