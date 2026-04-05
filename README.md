# Java + AWS EKS + Gefyra (Beginner Step-by-Step)

This folder contains a minimal Java app you can:
1. Build into a Docker image
2. Push to AWS ECR
3. Deploy to AWS EKS
4. Bridge with Gefyra so cluster traffic hits your local container

## Folder structure
- `src/...` : Java Spring Boot app
- `Dockerfile` : container image build
- `k8s/` : Kubernetes manifests

## What you will install on your laptop
- AWS CLI
- `kubectl`
- `eksctl`
- `helm`
- Docker

## Gefyra (project-local, no global install)

Run Gefyra through the repo wrapper script:

```bash
cd /Users/saikatmajumder/Desktop/learn/gefyra
chmod +x scripts/gefyra
./scripts/gefyra --help
```

The first run creates `.venv/` and installs Gefyra only for this project.
Use `./scripts/gefyra` instead of `gefyra` in all steps below.

## 0) Set variables (copy and edit)

```bash
export AWS_REGION=us-east-1
export CLUSTER_NAME=gefyra-eks-demo
export ECR_REPO=java-gefyra-aws-demo
export NAMESPACE=demo
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export IMAGE_URI=${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO}:v1
```

## 1) Create EKS cluster (new project path)

```bash
eksctl create cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --nodes 2 \
  --node-type t3.medium
```

Check cluster:

```bash
kubectl get nodes
```

## 2) Install AWS Load Balancer Controller (recommended for EKS)

Create IAM OIDC provider (if not already present):

```bash
eksctl utils associate-iam-oidc-provider \
  --cluster "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --approve
```

Install controller using Helm (official chart):

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update

kubectl create namespace kube-system --dry-run=client -o yaml | kubectl apply -f -

helm upgrade --install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName="$CLUSTER_NAME" \
  --set region="$AWS_REGION" \
  --set serviceAccount.create=true
```

Wait until ready:

```bash
kubectl -n kube-system rollout status deploy/aws-load-balancer-controller
```

## 3) Build and push Java image to ECR

Create ECR repo (first time only):

```bash
aws ecr create-repository --repository-name "$ECR_REPO" --region "$AWS_REGION" || true
```

Login Docker to ECR:

```bash
aws ecr get-login-password --region "$AWS_REGION" \
  | docker login --username AWS --password-stdin "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
```

Build and push:

```bash
cd /Users/saikatmajumder/Desktop/sam/java-gefyra-aws-demo
docker build -t "$IMAGE_URI" .
docker push "$IMAGE_URI"
```

## 4) Deploy app to EKS

```bash
kubectl apply -f k8s/namespace.yaml
sed "s|REPLACE_ME_IMAGE|$IMAGE_URI|g" k8s/deployment.yaml | kubectl apply -f -
kubectl apply -f k8s/service.yaml

kubectl -n "$NAMESPACE" rollout status deploy/java-demo
kubectl -n "$NAMESPACE" get pods,svc
```

Quick test:

```bash
kubectl -n "$NAMESPACE" port-forward svc/java-demo 8080:80
# in another terminal:
curl http://127.0.0.1:8080/hello
```

## 5) Enable Gefyra in EKS cluster

Install Gefyra resources using AWS preset:

```bash
./scripts/gefyra install --preset aws | kubectl apply -f -
```

Check Gefyra components:

```bash
kubectl -n gefyra get pods,svc
```

## 6) Create a Gefyra client and config file

Create client identity:

```bash
./scripts/gefyra clients create --client-id "$USER"
```

Generate local client file:

```bash
./scripts/gefyra clients config "$USER" -o /tmp/gefyra-client.json
```

Connect:

```bash
./scripts/gefyra connections connect -f /tmp/gefyra-client.json
./scripts/gefyra connections list
```

## 7) Run your local Java container through Gefyra

For fast local iteration, build a local-only image tag:

```bash
docker build -t java-demo-local:dev .
```

Run with cluster env wiring:

```bash
./scripts/gefyra run \
  --image java-demo-local:dev \
  --name java-demo-local \
  --namespace "$NAMESPACE" \
  --connection-name default \
  --detach \
  --rm \
  --ports 8080:8080 \
  --env-from deploy/java-demo
```

Verify local container exists:

```bash
docker ps | grep java-demo-local
```

## 8) Bridge cluster traffic to your local container

Find Gefyra shadow deployment target:

```bash
kubectl -n "$NAMESPACE" get deploy | grep gefyra
```

In many setups target is `java-demo-gefyra`. Bridge:

```bash
./scripts/gefyra bridge \
  --name java-demo \
  --ports 80:8080 \
  --target java-demo-gefyra \
  --connection-name default
```

Now requests that normally hit `svc/java-demo` are redirected to your local container.

Verify:

```bash
kubectl -n "$NAMESPACE" run curlbox --rm -it --image=curlimages/curl --restart=Never -- \
  sh -c 'curl -s http://java-demo/hello'
```

## 9) Stop and clean up

Unbridge:

```bash
./scripts/gefyra bridge delete java-demo --connection-name default
```

Stop local Gefyra-run container:

```bash
./scripts/gefyra down
```

Disconnect:

```bash
./scripts/gefyra connections disconnect
```

Delete demo app:

```bash
kubectl delete ns "$NAMESPACE"
```

Delete EKS cluster (to stop AWS costs):

```bash
eksctl delete cluster --name "$CLUSTER_NAME" --region "$AWS_REGION"
```

## Troubleshooting (quick)
- If `gefyra connections connect` fails: verify `kubectl get nodes` works and `kubectl -n gefyra get pods` are healthy.
- If bridge fails: run `gefyra bridge list` and ensure `--target` matches the actual `*-gefyra` deployment.
- If app not reachable: check service and endpoints with `kubectl -n demo get svc,endpoints java-demo`.
- If ECR push fails: re-run Docker login command and confirm `ACCOUNT_ID` / `AWS_REGION` vars.
