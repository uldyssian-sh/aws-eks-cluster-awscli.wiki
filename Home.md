# aws-eks-cluster-awscli

## 🏗️ Architecture Overview
Production-ready Amazon EKS cluster deployment with enterprise-grade security and scalability.

### Core Components
- **EKS Control Plane**: Managed Kubernetes API server
- **Worker Nodes**: EC2 instances in Auto Scaling Groups
- **VPC Configuration**: Multi-AZ setup with public/private subnets
- **Security Groups**: Least-privilege network access
- **IAM Roles**: Service accounts and node permissions

## 🚀 Quick Start Guide

### Prerequisites
```bash
# Install required tools
aws --version  # AWS CLI v2.x
kubectl version --client  # kubectl v1.28+
eksctl version  # eksctl latest
```

### Deployment Steps
```bash
git clone https://github.com/uldyssian-sh/aws-eks-cluster-awscli.git
cd aws-eks-cluster-awscli
chmod +x *.sh

# Configure cluster parameters
vim cluster-config.yaml

# Deploy EKS cluster
./deploy-cluster.sh

# Verify deployment
kubectl get nodes
kubectl get pods -A
```

## 📋 Configuration Files

### cluster-config.yaml
```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: production-eks
  region: us-west-2
  version: "1.28"

vpc:
  cidr: "10.0.0.0/16"
  
nodeGroups:
  - name: worker-nodes
    instanceType: m5.large
    minSize: 2
    maxSize: 10
    desiredCapacity: 3
    volumeSize: 100
    ssh:
      allow: false
```

### Security Configuration
```bash
# Enable encryption at rest
aws eks create-cluster --encryption-config '[{"resources":["secrets"],"provider":{"keyId":"arn:aws:kms:region:account:key/key-id"}}]'

# Configure RBAC
kubectl apply -f rbac-config.yaml
```

## 🔐 Security Features

### Network Security
- **Private Subnets**: Worker nodes in private subnets only
- **Security Groups**: Restricted ingress/egress rules
- **NACLs**: Additional network-level protection
- **VPC Flow Logs**: Network traffic monitoring

### Identity & Access
- **IAM Roles for Service Accounts (IRSA)**: Fine-grained permissions
- **RBAC**: Kubernetes role-based access control
- **Pod Security Standards**: Enforce security policies
- **Secrets Encryption**: KMS-encrypted etcd secrets

### Compliance
- **CIS Benchmarks**: Security hardening guidelines
- **SOC 2**: Compliance-ready configuration
- **GDPR**: Data protection measures

## 📊 Monitoring & Observability

### CloudWatch Integration
```bash
# Enable Container Insights
aws eks create-addon --cluster-name production-eks --addon-name aws-for-fluent-bit
```

### Prometheus Stack
```bash
# Install Prometheus Operator
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/kube-prometheus-stack
```

### Logging
- **Control Plane Logs**: API server, audit, authenticator
- **Application Logs**: Fluent Bit to CloudWatch
- **VPC Flow Logs**: Network traffic analysis

## 🛠️ Troubleshooting Guide

### Common Issues

#### Node Group Creation Fails
```bash
# Check IAM permissions
aws sts get-caller-identity
aws iam list-attached-role-policies --role-name eksctl-cluster-nodegroup-NodeInstanceRole

# Verify subnet configuration
aws ec2 describe-subnets --filters "Name=vpc-id,Values=vpc-xxxxx"
```

#### Pod Networking Issues
```bash
# Check VPC CNI
kubectl get daemonset aws-node -n kube-system
kubectl logs -n kube-system -l k8s-app=aws-node

# Verify security groups
aws ec2 describe-security-groups --group-ids sg-xxxxx
```

#### Authentication Problems
```bash
# Update kubeconfig
aws eks update-kubeconfig --region us-west-2 --name production-eks

# Verify cluster access
kubectl auth can-i get pods --all-namespaces
```

## 🔗 Official Documentation

### AWS EKS Resources
- [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/)
- [EKS Best Practices Guide](https://aws.github.io/aws-eks-best-practices/)
- [EKS Workshop](https://www.eksworkshop.com/)
- [AWS CLI EKS Commands](https://docs.aws.amazon.com/cli/latest/reference/eks/)

### Kubernetes Documentation
- [Kubernetes Official Docs](https://kubernetes.io/docs/)
- [kubectl Command Reference](https://kubernetes.io/docs/reference/kubectl/)
- [Kubernetes API Reference](https://kubernetes.io/docs/reference/kubernetes-api/)

### Security & Compliance
- [EKS Security Best Practices](https://aws.github.io/aws-eks-best-practices/security/docs/)
- [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

### Networking
- [Amazon VPC CNI Plugin](https://github.com/aws/amazon-vpc-cni-k8s)
- [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/)
- [Calico Network Policies](https://docs.projectcalico.org/about/about-calico)

## 🤝 Contributing

### Development Workflow
1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Test in development environment
4. Run security scans
5. Submit pull request with detailed description

### Testing
```bash
# Run cluster validation
./scripts/validate-cluster.sh

# Security scan
kube-bench run --targets node,policies,managedservices
```

## 📄 License
MIT License - see LICENSE file for details.
