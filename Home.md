# AWS EKS Cluster AWSCLI

Complete AWS EKS deployment automation using AWS CLI and shell scripts.

## 🏗️ Architecture Overview

This solution provides production-ready Amazon EKS cluster deployment with:
- Multi-AZ node groups for high availability
- VPC and subnet configuration
- Security groups and IAM roles
- Add-ons: CoreDNS, kube-proxy, VPC CNI

## 🚀 Quick Start

### Prerequisites
- AWS CLI v2.x configured with admin permissions
- kubectl v1.28+
- eksctl (optional)
- Bash 4.0+

### Deployment
```bash
git clone https://github.com/uldyssian-sh/aws-eks-cluster-awscli.git
cd aws-eks-cluster-awscli
chmod +x *.sh
./deploy-cluster.sh
```

## 📋 Components

### Core Scripts
- `deploy-cluster.sh` - Main deployment script
- `configure-vpc.sh` - VPC and networking setup
- `setup-nodegroups.sh` - Worker node configuration
- `install-addons.sh` - EKS add-ons installation

### Configuration Files
- `cluster-config.yaml` - EKS cluster parameters
- `vpc-config.json` - Network configuration
- `nodegroup-config.yaml` - Node group settings

## 🔧 Configuration

### Cluster Settings
```yaml
cluster:
  name: production-eks
  version: "1.28"
  region: us-west-2
  zones: [us-west-2a, us-west-2b, us-west-2c]
```

### Node Groups
```yaml
nodeGroups:
  - name: worker-nodes
    instanceType: m5.large
    minSize: 2
    maxSize: 10
    desiredCapacity: 3
```

## 🔐 Security Features

- **IAM Roles**: Least privilege access
- **Security Groups**: Restricted ingress/egress
- **Encryption**: EBS volumes and secrets
- **Network Policies**: Pod-to-pod communication control

## 📊 Monitoring & Logging

- CloudWatch Container Insights
- VPC Flow Logs
- EKS Control Plane Logging
- Prometheus/Grafana integration

## 🔗 Documentation Links

### AWS Official Documentation
- [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/)
- [EKS Best Practices Guide](https://aws.github.io/aws-eks-best-practices/)
- [AWS CLI EKS Commands](https://docs.aws.amazon.com/cli/latest/reference/eks/)

### Kubernetes Resources
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [kubectl Reference](https://kubernetes.io/docs/reference/kubectl/)
- [Kubernetes API Reference](https://kubernetes.io/docs/reference/kubernetes-api/)

### Networking & Security
- [Amazon VPC CNI Plugin](https://github.com/aws/amazon-vpc-cni-k8s)
- [EKS Security Best Practices](https://aws.github.io/aws-eks-best-practices/security/docs/)
- [IAM Roles for Service Accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)

## 🛠️ Troubleshooting

### Common Issues
- **Node Group Creation Fails**: Check IAM permissions and subnet availability
- **Pod Networking Issues**: Verify VPC CNI configuration
- **Authentication Problems**: Update kubeconfig with `aws eks update-kubeconfig`

### Debug Commands
```bash
# Check cluster status
aws eks describe-cluster --name production-eks

# Verify node groups
kubectl get nodes -o wide

# Check pod networking
kubectl get pods -A -o wide
```

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/enhancement`)
3. Test changes in development environment
4. Submit pull request with detailed description

## 📄 License

MIT License - see LICENSE file for details.
