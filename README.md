# WordPress on Kubernetes with Helm

This project migrates the official Docker Compose WordPress application to Kubernetes.

The application runs on a Minikube Kubernetes cluster hosted on an AWS EC2 instance and uses Amazon ECR for container images.

## Architecture

The deployment includes:

* WordPress Deployment with 2 replicas
* WordPress ClusterIP Service
* NGINX Ingress Controller
* WordPress Ingress
* MariaDB StatefulSet
* MariaDB headless Service
* PersistentVolumeClaim for MariaDB storage
* Kubernetes Secret for database credentials
* Amazon ECR private repositories
* Prometheus and Grafana monitoring through kube-prometheus-stack
* Helm for managing the Kubernetes application

Traffic flow:

```text
Client
  |
  v
NGINX Ingress Controller
  |
  v
WordPress Service
  |
  +-------------------+
  |                   |
  v                   v
WordPress Pod      WordPress Pod
  |                   |
  +---------+---------+
            |
            v
      MariaDB Service
            |
            v
      MariaDB StatefulSet
            |
            v
           PVC
```

## Container Images

The application uses images stored in private Amazon ECR repositories:

```text
892485120824.dkr.ecr.us-east-1.amazonaws.com/wordpress:latest
892485120824.dkr.ecr.us-east-1.amazonaws.com/mariadb:10.6.4-focal
```

## Prerequisites

The Kubernetes environment requires:

* Docker
* kubectl
* Minikube
* Helm
* AWS CLI
* Access to the private Amazon ECR repositories

## Start Minikube

The cluster used for this project was created with:

```bash
minikube start \
  --driver=docker \
  --cpus=3 \
  --memory=12000 \
  --disk-size=25g
```

## Install NGINX Ingress Controller

```bash
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --version 4.15.1
```

Verify:

```bash
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
kubectl get ingressclass
```

## Create Application Namespace

```bash
kubectl create namespace wordpress
```

## ECR Authentication

The ECR repositories are private, so Kubernetes needs credentials to pull the images.

Create the image pull secret:

```bash
kubectl create secret docker-registry ecr-secret \
  --docker-server=892485120824.dkr.ecr.us-east-1.amazonaws.com \
  --docker-username=AWS \
  --docker-password="$(aws ecr get-login-password --region us-east-1)" \
  --namespace wordpress
```

The ECR authentication token is intentionally not stored in this repository.

## Database Credentials

Copy the provided example:

```bash
cd wordpress-chart

cp values-secret.example.yaml values-secret.yaml
```

Edit `values-secret.yaml` and provide the database passwords.

`values-secret.yaml` is excluded from Git using `.gitignore`.

## Install the Application

From the Helm chart directory:

```bash
helm lint . -f values-secret.yaml
```

Preview the generated Kubernetes manifests:

```bash
helm template wordpress-app . \
  -f values-secret.yaml
```

Install:

```bash
helm upgrade --install wordpress-app . \
  --namespace wordpress \
  -f values-secret.yaml
```

## Verify the Deployment

```bash
kubectl get pods -n wordpress
kubectl get deployments -n wordpress
kubectl get statefulsets -n wordpress
kubectl get svc -n wordpress
kubectl get ingress -n wordpress
kubectl get pvc -n wordpress
```

Expected application workloads:

```text
MariaDB:   1 StatefulSet replica
WordPress: 2 Deployment replicas
```

## Persistent Storage

MariaDB uses a PersistentVolumeClaim created through the StatefulSet `volumeClaimTemplates`.

The database data is mounted at:

```text
/var/lib/mysql
```

This allows database data to survive container replacement.

## Monitoring

Monitoring is provided by `kube-prometheus-stack`, which includes Prometheus, Grafana, kube-state-metrics, Alertmanager, and node-exporter.

Install it with:

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts

helm repo update

helm upgrade --install kube-prometheus-stack \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace
```

Verify:

```bash
kubectl get pods -n monitoring
```

### Current Pod Status

Grafana uses the following PromQL query to display the current readiness of WordPress and MariaDB containers:

```promql
kube_pod_container_status_ready{
  namespace="wordpress",
  container=~"wordpress|mariadb"
}
```

### WordPress Health Over Time

The historical panel counts ready WordPress containers:

```promql
sum(
  kube_pod_container_status_ready{
    namespace="wordpress",
    container="wordpress"
  }
) or vector(0)
```

The dashboard interprets the values as:

```text
2 = HEALTHY
1 = DEGRADED
0 = DOWN
```

## Security

Sensitive database credentials are not committed to Git.

The repository contains:

```text
values-secret.example.yaml
```

while the real:

```text
values-secret.yaml
```

is excluded through `.gitignore`.

The temporary ECR authorization token is also created directly in Kubernetes and is not stored in the repository.

## Helm Chart Structure

```text
wordpress-chart/
├── Chart.yaml
├── values.yaml
├── values-secret.example.yaml
└── templates/
    ├── mariadb-secret.yaml
    ├── mariadb-service.yaml
    ├── mariadb-statefulset.yaml
    ├── wordpress-deployment.yaml
    ├── wordpress-ingress.yaml
    └── wordpress-service.yaml
```

## Technologies

* Kubernetes
* Minikube
* Docker
* Helm
* NGINX Ingress Controller
* WordPress
* MariaDB
* Amazon EC2
* Amazon ECR
* Prometheus
* Grafana

