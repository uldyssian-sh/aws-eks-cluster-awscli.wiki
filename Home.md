# AWS EKS Cluster AWSCLI

☁️ AWS EKS Deployment Scripts - One-click Kubernetes cluster setup

## 🚀 Quick Start

### Prerequisites
- AWS CLI configured with appropriate permissions
- kubectl installed
- Docker installed

### Deployment Steps
```bash
git clone https://github.com/uldyssian-sh/aws-eks-cluster-awscli.git
cd aws-eks-cluster-awscli
chmod +x *.sh
./deploy-eks.sh
```

## 📋 Features
- ✅ One-click EKS cluster deployment
- ✅ Production-ready configuration
- ✅ Security best practices
- ✅ Automated node group setup
- ✅ RBAC configuration

## 🔧 Configuration
Edit configuration files before deployment:
- `cluster-config.yaml` - Cluster settings
- `nodegroup-config.yaml` - Node group configuration

## 📚 Resources
- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/)
- [kubectl Documentation](https://kubernetes.io/docs/reference/kubectl/)
- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/)

## 🤝 Contributing
1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request
