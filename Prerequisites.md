# Prerequisites for AWS EKS

Complete setup requirements and preparation steps for EKS deployment.

## 🛠️ Required Tools

### AWS CLI v2
```bash
# Install AWS CLI v2
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Verify installation
aws --version
```

**Official Documentation:** [Installing AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

### kubectl
```bash
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Verify installation
kubectl version --client
```

**Official Documentation:** [Install kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)

### eksctl
```bash
# Install eksctl
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# Verify installation
eksctl version
```

**Official Documentation:** [eksctl Installation](https://eksctl.io/installation/)

## 🔐 AWS Account Setup

### IAM Permissions
Your AWS user/role needs these permissions:
- **AmazonEKSClusterPolicy**
- **AmazonEKSWorkerNodePolicy** 
- **AmazonEKS_CNI_Policy**
- **AmazonEC2ContainerRegistryReadOnly**
- **EC2FullAccess** (for VPC/subnet management)
- **IAMFullAccess** (for service roles)

**AWS Documentation:** [Amazon EKS IAM policies](https://docs.aws.amazon.com/eks/latest/userguide/security-iam-awsmanpol.html)

### Service Quotas
Check these AWS service limits:
- **EC2 instances** - Ensure sufficient quota for worker nodes
- **Elastic IPs** - For NAT gateways (if using)
- **VPCs** - Default limit is 5 per region
- **Security Groups** - Default limit is 2500 per VPC

**AWS Documentation:** [Amazon EKS service quotas](https://docs.aws.amazon.com/eks/latest/userguide/service-quotas.html)

## 🌐 Network Requirements

### VPC Considerations
- **CIDR Block:** Choose non-overlapping CIDR (e.g., 10.0.0.0/16)
- **Subnets:** Minimum 2 subnets in different AZs
- **Internet Gateway:** Required for public subnets
- **NAT Gateway:** Required for private subnets (recommended)

**AWS Documentation:** [Cluster VPC considerations](https://docs.aws.amazon.com/eks/latest/userguide/network_reqs.html)

### Security Groups
EKS automatically creates security groups, but you can customize:
- **Cluster security group** - Controls cluster API server access
- **Node security group** - Controls worker node communication

**AWS Documentation:** [Amazon EKS security group requirements](https://docs.aws.amazon.com/eks/latest/userguide/sec-group-reqs.html)

## 💰 Cost Considerations

### EKS Pricing
- **Control Plane:** $0.10 per hour per cluster
- **Worker Nodes:** Standard EC2 pricing
- **Data Transfer:** Standard AWS data transfer rates
- **Add-ons:** Some AWS add-ons have additional costs

**AWS Documentation:** [Amazon EKS pricing](https://aws.amazon.com/eks/pricing/)

### Cost Optimization Tips
- Use **Spot Instances** for non-critical workloads (up to 90% savings)
- Enable **Cluster Autoscaler** to avoid over-provisioning
- Consider **Graviton2 instances** for better price/performance
- Use **Reserved Instances** for predictable workloads

## 🔧 Development Environment

### Local Development
```bash
# Install Docker (for local testing)
sudo apt-get update
sudo apt-get install docker.io
sudo usermod -aG docker $USER

# Install Helm (package manager for Kubernetes)
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Install k9s (Kubernetes CLI UI)
curl -sS https://webinstall.dev/k9s | bash
```

### IDE Extensions
- **VS Code:** Kubernetes extension
- **IntelliJ:** Kubernetes plugin
- **Vim:** vim-kubernetes plugin

## 📋 Pre-deployment Checklist

### AWS Account Readiness
- [ ] AWS CLI configured with appropriate credentials
- [ ] IAM permissions verified
- [ ] Service quotas checked
- [ ] Region selected (consider latency and compliance)

### Network Planning
- [ ] VPC CIDR block planned
- [ ] Subnet strategy defined
- [ ] Security group rules planned
- [ ] DNS resolution strategy

### Security Preparation
- [ ] KMS key for envelope encryption (optional)
- [ ] Certificate management strategy
- [ ] RBAC planning
- [ ] Pod security standards consideration

### Monitoring Setup
- [ ] CloudWatch logging strategy
- [ ] Metrics collection planning
- [ ] Alerting requirements defined
- [ ] Cost monitoring setup

## 🚨 Common Prerequisites Issues

### AWS CLI Configuration
```bash
# Issue: AWS CLI not configured
aws configure list

# Solution: Configure credentials
aws configure
```

### kubectl Context
```bash
# Issue: kubectl not pointing to correct cluster
kubectl config current-context

# Solution: Update kubeconfig
aws eks update-kubeconfig --region us-west-2 --name your-cluster-name
```

### Permission Errors
```bash
# Issue: Insufficient IAM permissions
aws sts get-caller-identity

# Check attached policies
aws iam list-attached-user-policies --user-name your-username
```

## 📚 Additional Resources

### AWS Documentation
- [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/)
- [EKS Best Practices Guide](https://aws.github.io/aws-eks-best-practices/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)

### Community Resources
- [EKS Workshop](https://www.eksworkshop.com/)
- [AWS Containers Blog](https://aws.amazon.com/blogs/containers/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

### Tools and Utilities
- [eksctl Documentation](https://eksctl.io/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Helm Documentation](https://helm.sh/docs/)

---

**Next Step:** Once prerequisites are complete, proceed to [Architecture Overview](Architecture-Overview) or jump directly to [Quick Start Guide](Quick-Start-Guide).