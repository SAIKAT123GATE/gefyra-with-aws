# EKS + Gefyra End-to-End Runbook

This file captures the exact workflow used to deploy this project to AWS EKS and route traffic to a local dev container with Gefyra.

## 1) AWS Console Setup

1. Create EKS cluster: `gefyra-eks-demo` in `eu-north-1`.
2. Create managed node group (minimum 1 node; 2 nodes helps scheduling).
3. Create ECR private repository: `java-gefyra-aws-demo`.
4. Install EKS add-ons:
   - CoreDNS
   - kube-proxy
   - Amazon VPC CNI
   - Amazon EBS CSI Driver (important for Gefyra stowaway PVC)

## 2) CloudShell: Cluster + Image + Deploy

```bash
export AWS_REGION=eu-north-1
export CLUSTER_NAME=gefyra-eks-demo
export ECR_REPO=java-gefyra-aws-demo
export NAMESPACE=demo
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export IMAGE_URI=${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO}:v1

aws eks update-kubeconfig --name "$CLUSTER_NAME" --region "$AWS_REGION"
kubectl get nodes
```

Upload `deploy.tar.gz` to CloudShell, then:

```bash
mkdir -p ~/gefyra
tar -xzf ~/deploy.tar.gz -C ~/gefyra
cd ~/gefyra

aws ecr get-login-password --region "$AWS_REGION" \
| docker login --username AWS --password-stdin ${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com

docker build -t "$IMAGE_URI" .
docker push "$IMAGE_URI"

kubectl apply -f k8s/namespace.yaml
sed "s|REPLACE_ME_IMAGE|$IMAGE_URI|g" k8s/deployment.yaml | kubectl apply -f -
kubectl apply -f k8s/service.yaml
kubectl -n "$NAMESPACE" rollout status deploy/java-demo
kubectl -n "$NAMESPACE" get pods,svc
```

Expose externally:

```bash
kubectl -n demo patch svc java-demo -p '{"spec":{"type":"LoadBalancer"}}'
kubectl -n demo get svc java-demo -w
```

## 3) CloudShell: Install Gefyra in Cluster

```bash
python3 -m pip install --user --upgrade "gefyra>=2,<3" click tabulate alive-progress
~/.local/bin/gefyra install --preset aws | kubectl apply -f -
kubectl -n gefyra get pods
```

Create client config:

```bash
~/.local/bin/gefyra clients create --client-id "$USER"
~/.local/bin/gefyra clients config "$USER" -o /tmp/gefyra-client.json
```

Download `/tmp/gefyra-client.json` from CloudShell to laptop.

## 4) Laptop: Project-Local Gefyra (No Global Install)

From repo root:

```bash
cd /Users/saikatmajumder/Desktop/learn/gefyra
./scripts/gefyra connections connect -f ~/Downloads/gefyra-client.json
./scripts/gefyra connections list
```

## 5) Local Run + Bridge (Working Target Pattern)

Important:
- Use deployment target format: `deployment/<deploy-name>/<container-name>`
- For `java-demo-v2`, container name was `java-gefyra-aws-demo`

Example for `java-demo-v2`:

```bash
./scripts/gefyra run \
  --image java-demo-local:dev \
  --name java-demo-local-v2 \
  --namespace demo \
  --connection-name default \
  --detach \
  --rm \
  --expose 8080:8080 \
  --env-from deployment/java-demo-v2/java-gefyra-aws-demo

./scripts/gefyra bridge \
  --name java-demo-local-v2 \
  --ports 8080:8080 \
  --namespace demo \
  --target deployment/java-demo-v2/java-gefyra-aws-demo \
  --connection-name default
```

Check:

```bash
./scripts/gefyra list --bridges
```

## 6) Fast Loop for Local Code Changes

```bash
cd /Users/saikatmajumder/Desktop/learn/gefyra
docker build --no-cache -t java-demo-local:dev .
docker rm -f java-demo-local-v2 2>/dev/null || true
./scripts/gefyra run \
  --image java-demo-local:dev \
  --name java-demo-local-v2 \
  --namespace demo \
  --connection-name default \
  --detach \
  --rm \
  --expose 8080:8080 \
  --env-from deployment/java-demo-v2/java-gefyra-aws-demo
```

Then test:

```bash
curl -s http://<LB-DNS>/hello
```

## 7) Verify Traffic Is Reaching Local

1. Change `/hello` response text locally to a unique marker.
2. Rebuild and re-run local Gefyra container.
3. Test from inside cluster:

```bash
kubectl -n demo run curlbox --rm -it --image=curlimages/curl --restart=Never -- sh -c 'curl -s http://java-demo-v2/hello'
```

If marker appears, request is reaching local.

## 8) Common Issues + Fixes

### A) `Error: No module named ...`

Install missing dependency in repo venv:

```bash
./.venv/bin/pip install alive-progress click tabulate
```

### B) `KUBE_CONFIG_FILE ... not found`

Local machine needs kubeconfig to run Gefyra commands that touch cluster state.

### C) `Bind for 0.0.0.0:8080 failed: port is already allocated`

Stop container using 8080:

```bash
docker rm -f java-demo-local java-demo-local-v2 local-check 2>/dev/null || true
```

### D) Stale bridge (`INSTALLED` with old pod)

- Pod names change after rollout.
- Use deployment target, not pod target, for stability.
- If stale state blocks new bridge, disconnect/reconnect local Gefyra state and recreate run + bridge.

### E) `Too many pods` / stowaway Pending

- Scale node group up.
- Ensure EBS CSI add-on is active with correct IAM role/policy.

## 9) Cleanup (Cost Control)

```bash
./scripts/gefyra connections disconnect default || true
docker rm -f $(docker ps -aq --filter "name=gefyra") 2>/dev/null || true
docker rm -f $(docker ps -aq --filter "name=java-demo-local") 2>/dev/null || true
```

Cloud cleanup:

```bash
kubectl delete ns demo
```

Then delete EKS cluster and node groups from AWS Console when done.
