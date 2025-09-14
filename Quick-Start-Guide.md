# Quick Start Guide - Deploy EKS in 15 Minutes

Get your first EKS cluster running quickly with this streamlined guide.

## 🎯 What You'll Build

- **EKS Cluster** with managed node groups
- **VPC** with public/private subnets across 3 AZs
- **Essential add-ons** (AWS Load Balancer Controller, EBS CSI)
- **Sample application** to verify functionality

## ⚡ Prerequisites (5 minutes)

### Required Tools
```bash
# Install AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Install eksctl
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
```

### AWS Configuration
```bash
# Configure AWS credentials
aws configure
# AWS Access Key ID: [Your Access Key]
# AWS Secret Access Key: [Your Secret Key]
# Default region name: us-west-2
# Default output format: json

# Verify configuration
aws sts get-caller-identity
```

## 🚀 Deploy EKS Cluster (8 minutes)

### Step 1: Create Cluster Configuration
```yaml
# cluster-config.yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: quickstart-cluster
  region: us-west-2
  version: "1.28"

vpc:
  cidr: "10.0.0.0/16"
  nat:
    gateway: Single

managedNodeGroups:
  - name: quickstart-nodes
    instanceType: t3.medium
    desiredCapacity: 2
    minSize: 1
    maxSize: 4
    volumeSize: 20
    ssh:
      allow: false
    iam:
      withAddonPolicies:
        autoScaler: true
        awsLoadBalancerController: true
        ebs: true

addons:
  - name: vpc-cni
  - name: coredns
  - name: kube-proxy
  - name: aws-ebs-csi-driver
```

### Step 2: Deploy the Cluster
```bash
# Create the cluster (takes ~10-15 minutes)
eksctl create cluster -f cluster-config.yaml

# Verify cluster is ready
kubectl get nodes
kubectl get pods -A
```

## 🔧 Install Essential Add-ons (2 minutes)

### AWS Load Balancer Controller
```bash
# Create IAM service account
eksctl create iamserviceaccount \
  --cluster=quickstart-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name=AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::aws:policy/ElasticLoadBalancingFullAccess \
  --approve

# Install via Helm
helm repo add eks https://aws.github.io/eks-charts
helm repo update
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=quickstart-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

### Cluster Autoscaler
```bash
# Install cluster autoscaler
kubectl apply -f https://raw.githubusercontent.com/kubernetes/autoscaler/master/cluster-autoscaler/cloudprovider/aws/examples/cluster-autoscaler-autodiscover.yaml

# Configure for your cluster
kubectl -n kube-system annotate deployment.apps/cluster-autoscaler cluster-autoscaler.kubernetes.io/safe-to-evict="false"
kubectl -n kube-system edit deployment.apps/cluster-autoscaler

# Add these flags to the cluster-autoscaler container:
# --node-group-auto-discovery=asg:tag=k8s.io/cluster-autoscaler/enabled,k8s.io/cluster-autoscaler/quickstart-cluster
# --balance-similar-node-groups
# --skip-nodes-with-system-pods=false
```

## 🎯 Deploy Sample Application

### Create Sample App
```yaml
# sample-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-app
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: sample-app
  template:
    metadata:
      labels:
        app: sample-app
    spec:
      containers:
      - name: app
        image: nginx:latest
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: sample-app-service
  namespace: default
spec:
  selector:
    app: sample-app
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: sample-app-ingress
  namespace: default
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: sample-app-service
            port:
              number: 80
```

### Deploy and Test
```bash
# Deploy the application
kubectl apply -f sample-app.yaml

# Check deployment status
kubectl get deployments
kubectl get pods
kubectl get services
kubectl get ingress

# Get the load balancer URL
kubectl get ingress sample-app-ingress -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'

# Test the application (wait 2-3 minutes for ALB to be ready)
curl http://[ALB-HOSTNAME]
```

## ✅ Verification Checklist

### Cluster Health
```bash
# Check cluster status
eksctl get cluster --name quickstart-cluster

# Verify nodes are ready
kubectl get nodes -o wide

# Check system pods
kubectl get pods -n kube-system

# Verify add-ons
kubectl get deployment -n kube-system aws-load-balancer-controller
kubectl get deployment -n kube-system cluster-autoscaler
```

### Application Health
```bash
# Check application pods
kubectl get pods -l app=sample-app

# Verify service endpoints
kubectl get endpoints sample-app-service

# Test ingress
kubectl describe ingress sample-app-ingress
```

## 🔧 Common Issues and Quick Fixes

### Issue: Nodes not joining cluster
```bash
# Check node group status
eksctl get nodegroup --cluster quickstart-cluster

# Verify IAM roles
aws iam get-role --role-name eksctl-quickstart-cluster-nodegroup-NodeInstanceRole
```

### Issue: Load balancer controller not working
```bash
# Check controller logs
kubectl logs -n kube-system deployment/aws-load-balancer-controller

# Verify IAM service account
kubectl describe sa aws-load-balancer-controller -n kube-system
```

### Issue: Pods stuck in pending
```bash
# Check node resources
kubectl describe nodes

# Check pod events
kubectl describe pod [POD-NAME]

# Verify cluster autoscaler
kubectl logs -n kube-system deployment/cluster-autoscaler
```

## 🧹 Cleanup (Optional)

When you're done testing:

```bash
# Delete the sample application
kubectl delete -f sample-app.yaml

# Delete the cluster (this will delete all resources)
eksctl delete cluster --name quickstart-cluster

# Verify cleanup
aws eks list-clusters
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=eksctl-quickstart-cluster-cluster/VPC"
```

## 🎓 Next Steps

Now that you have a working EKS cluster:

1. **[Security Hardening](Pod-Security-Standards)** - Implement security best practices
2. **[Monitoring Setup](CloudWatch-Container-Insights)** - Add observability
3. **[Cost Optimization](Spot-Instances)** - Reduce operational costs
4. **[CI/CD Integration](GitOps-with-ArgoCD)** - Automate deployments

## 💡 Pro Tips

### Resource Optimization
```bash
# Use spot instances for cost savings
eksctl create nodegroup \
  --cluster=quickstart-cluster \
  --name=spot-nodes \
  --instance-types=t3.medium,t3.large \
  --spot \
  --nodes-min=1 \
  --nodes-max=10
```

### Monitoring Setup
```bash
# Enable CloudWatch Container Insights
aws eks update-cluster-config \
  --region us-west-2 \
  --name quickstart-cluster \
  --logging '{"enable":["api","audit","authenticator","controllerManager","scheduler"]}'
```

### Security Enhancement
```bash
# Enable envelope encryption
aws eks update-cluster-config \
  --region us-west-2 \
  --name quickstart-cluster \
  --encryption-config '[{"resources":["secrets"],"provider":{"keyArn":"arn:aws:kms:us-west-2:ACCOUNT:key/KEY-ID"}}]'
```

---

**Congratulations!** 🎉 You now have a production-ready EKS cluster. Explore the other wiki pages for advanced configurations and best practices.