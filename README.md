# Churn Model MLOps Project

A simple demonstration of MLOps practices for a customer churn prediction model.

## What Does This Model Do?

**Example:**

Imagine you run a telecom company with thousands of customers. Some customers are happy and stay for years, while others leave (churn) after a few months. This model predicts which customers are likely to leave.

**Example Customer:**

- **Sarah** is 45 years old
- Been a customer for 24 months
- Pays $79.99/month
- Total spent: $1,920
- Called customer support 3 times this month

**Model Prediction:**

```json
{
  "churn": 1,
  "churn_probability": 0.73
}
```

**Translation:** Sarah has a **73% chance of canceling her subscription**. Why? She's calling support frequently (unhappy) and paying relatively high fees. Your business can now:

- Offer her a discount
- Reach out with personalized support
- Prevent losing her before she leaves

**The model looks at patterns** like:

- High monthly charges → More likely to churn
- More support calls → Customer is frustrated
- Low tenure → Haven't built loyalty yet

This helps businesses **save customers proactively** instead of reacting after they've already left!

## Project Structure

```
churn-model/
├── generate_data.py          # Generate synthetic churn dataset
├── train.py                   # Train the model
├── api.py                     # FastAPI inference server
├── requirements.txt           # Python dependencies
├── Dockerfile                 # Container image
├── .dvc/config               # DVC configuration
├── models/
│   └── churn_model.pkl.dvc   # DVC metadata for model
├── data/
│   └── churn_data.csv        # Dataset
├── k8s/
│   ├── deployment.yaml       # Kubernetes deployment
│   └── inference.yaml        # KServe inference service
├── .github/workflows/
│   └── mlops-pipeline.yaml   # GitHub Actions CI/CD
└── argocd/
    └── application.yaml      # ArgoCD application
```

## MLOps Pipeline Steps

### 1. Initial Setup

```bash
# Create virtual environment
python  -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Generate dataset
python generate_data.py

# Train model
python train.py

# Test API locally
python api.py
# Visit http://localhost:8000/docs
```

- Create S3 bucket in AWS and create a folder models and datasets

```sh
# 1. Create the bucket (replace 'us-east-1' with your preferred region if needed)
aws s3 mb s3://sai-mlops-s3-bucket --region us-east-1

# 2. Create the 'models' folder
aws s3api put-object --bucket sai-mlops-s3-bucket --key models/

# 3. Create the 'datasets' folder
aws s3api put-object --bucket sai-mlops-s3-bucket --key datasets/

aws s3 ls s3://sai-mlops-s3-bucket/ # verify the folders
```

### 2. DVC Setup (Data Version Control)

```bash
# Initialize DVC
dvc init

# dvc init -f

# Configure S3 remote
# Add a remote for datasets
dvc remote add -d dataset-remote s3://sai-mlops-s3-bucket/datasets

# Add a remote for models
dvc remote add model-remote s3://sai-mlops-s3-bucket/models

# Track dataset
dvc add data/churn_data.csv

# Track model
dvc add models/churn_model.pkl

# Push dataset to the datasets folder
dvc push data/churn_data.csv -r dataset-remote # s3 permission role required

# Push model to the models folder
dvc push models/churn_model.pkl -r model-remote

ls data/  # Will see churn_data.csv and churn_data.csv.dvc(S3 bucket related info - md5, size, hash, path of mail file) both will be available.

git status

vim .gitignore # add .dvc

# Commit DVC metadata
git add models/churn_model.pkl.dvc .dvc/ .gitignore
git commit -m "Track model with DVC"

# git push
git push https://github.com/nsaishiva/mlops-cicd-kubernetes.git # Then provide the credentials.


```

### 3. Push Model to S3

After training the model and setting up DVC:

```bash
# Configure AWS credentials (if not already done)
export AWS_ACCESS_KEY_ID=your-key
export AWS_SECRET_ACCESS_KEY=your-secret
export AWS_DEFAULT_REGION=us-east-1

# Create S3 bucket
aws s3 mb s3://my-bucket

# Push model to S3 using DVC
dvc push

aws s3 cp models/churn_model.pkl s3://sai-mlops-s3-bucket/models/

# Verify model and dataset is in S3
apt install awscli
aws s3 ls s3://sai-mlops-s3-bucket/models --recursive
aws s3 ls s3://sai-mlops-s3-bucket/datasets --recursive
```

The model will be stored in S3 at: `s3://sai-mlops-s3-bucket/models/churn_model.pkl`

### 4. S3 Configuration

**Note:** This section is already covered in Step 3. S3 is used by DVC to store models.

### 5. Kubernetes with KIND

```bash
# Install Docker
sudo apt update && sudo apt upgrade -y
sudo apt install docker.io -y

docker --version

sudo usermod -aG docker $USER && newgrp docker
docker ps

# Install KIND

curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.31.0/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind

kind --version

# Install Kubectl

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x ./kubectl && sudo mv ./kubectl /usr/local/bin/kubectl

kubectl version --client

# Create KIND cluster
kind get clusters
kind create cluster --name churn-model
kubectl config current-context

```

### 6. KServe Setup

```bash
# Install Cert Manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml
kubectl get pods -n cert-manager

# Install helm
sudo snap install helm --classic

helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Install KServe CRDs - Create namespace, ServiceAccount and S3 secret for KServe
kubectl create namespace kserve

helm install kserve-crd oci://ghcr.io/kserve/charts/kserve-crd \
  --version v0.17.0 \
  -n kserve \
  --wait

# kubectl apply -f https://github.com/kserve/kserve/releases/download/v0.11.2/kserve.yaml

kubectl get crds

# Install KServe controller

helm install kserve oci://ghcr.io/kserve/charts/kserve \
  --version v0.17.0 \
  -n kserve \
  --set kserve.controller.deploymentMode=RawDeployment \
  --wait

kubectl get pods -n kserve

# Update k8s/svcaccount.yaml with your AWS credentials first
kubectl create ns ml

kubectl apply -f k8s/svcaccount.yaml # directly we can't access model in s3 so k8s SA is required.
kubectl get sa -n ml

# Deploy inference service
kubectl apply -f k8s/inference.yaml

kubectl get svc -n ml

# Check inference service
kubectl get inferenceservice -n ml

# Wait for it to be ready
kubectl get inferenceservice churn-predictor -n ml -w

kubectl port-forward svc/churn-predictor 6009:80 --add 0.0.0.0 -n ml

curl -X POST http://localhost:8080/v1/models/churn-predictor:predict \
  -H "Content-Type: application/json" \
  -d '{
    "instances": [
      [45, 24, 79.99, 1920.00, 3]
    ]
  }'

```

**Important:** Before deploying, update `k8s/serviceaccount.yaml` with your actual AWS credentials.

### 7. Test KServe Inference

```bash
# Get the inference service URL
INGRESS_HOST=$(kubectl get inferenceservice churn-predictor -n churn-model -o jsonpath='{.status.url}' | cut -d/ -f3)
SERVICE_HOSTNAME=$(kubectl get inferenceservice churn-predictor -n churn-model -o jsonpath='{.status.url}' | cut -d/ -f3)

# For local KIND cluster, port-forward
kubectl port-forward -n ml service/churn-predictor-predictor-default 8080:80

# Test prediction with curl
# Note: sklearn models expect data as arrays, not named features
# Order: age, tenure_months, monthly_charges, total_charges, num_support_calls
curl -X POST http://localhost:8080/v1/models/churn-predictor:predict \
  -H "Content-Type: application/json" \
  -d '{
    "instances": [
      [45, 24, 79.99, 1920.00, 3]
    ]
  }'
```

Expected response:
```json
{
  "predictions": [1]
}
```

### 8. GitHub Actions

Configure mlops-pipeline.yaml

**Required Secrets:**

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

**Pipeline Flow:**

1. Checkout code
2. Install dependencies
3. Generate dataset
4. Train model
5. Configure AWS credentials
6. Push model to S3 via DVC
7. Update inference.yaml with S3 model path
8. Commit updated inference.yaml
9. Commit changes (triggers ArgoCD)

### 9. ArgoCD (GitOps)

```bash
# Install ArgoCD
kind get clusters

kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml --server-side

kubectl get svc -n argocd

# Deploy application
kubectl apply -f argocd/application.yaml

kubectl get secret -n argocd
kubectl edit secret s3-secret -n churn-model

# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

VnzXnHQEX1NYmr8D

# Access ArgoCD UI
kubectl port-forward svc/argocd-server -n argocd 8090:443

127.0.0.1:8090

kubectl get pods -n churn-argocd
kubectl get secret -n churn-argocd
kubectl edit secrets s3-secret -n churn-argocd

kubectl get pods -n churn-argocd
kubectl get svc -n churn-argocd

kubectl port-forward  pod/churn-predictor-XXX 8114:80 --address 0.0.0.0 -n churn-model

```

## Complete MLOps Workflow

1. **Developer pushes code** → GitHub
2. **GitHub Actions triggered:**
   - checkout code
   - Install Dependencies
   - Generate Dataset
   - Trains model
   - Configure AWS credentials
   - Pushes model and Dataset to S3 (DVC)
   - Update inference.yaml with S3 model path
   - Commit changes (triggers ArgoCD)
4. **ArgoCD detects change** in `inference.yaml`
5. **ArgoCD syncs** → Deploys to Kubernetes
6. **KServe serves** the new model version

## API Usage

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "age": 45,
    "tenure_months": 24,
    "monthly_charges": 79.99,
    "total_charges": 1920.00,
    "num_support_calls": 3
  }'
```

Response:
```json
{
  "churn": 1,
  "churn_probability": 0.73
}
```

## Key Components

- **DVC**: Version control for data and models in S3
- **S3**: Remote storage for models and data
- **KServe**: Serverless ML inference on Kubernetes
- **KIND**: Local Kubernetes for testing
- **GitHub Actions**: CI/CD automation
- **ArgoCD**: GitOps continuous deployment


