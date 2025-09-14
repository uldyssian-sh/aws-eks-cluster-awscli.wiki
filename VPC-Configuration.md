# VPC Configuration for EKS

Comprehensive guide for designing and configuring VPC networking for Amazon EKS clusters.

## 🌐 VPC Design Principles

### Network Architecture Overview
```
┌─────────────────────────────────────────────────────────────┐
│                    VPC (10.0.0.0/16)                       │
├─────────────────────────────────────────────────────────────┤
│                  Internet Gateway                           │
├─────────────────────────────────────────────────────────────┤
│  AZ-A (us-west-2a)     │  AZ-B (us-west-2b)     │  AZ-C    │
├────────────────────────┼────────────────────────┼──────────┤
│ Public Subnet          │ Public Subnet          │ Public   │
│ 10.0.1.0/24           │ 10.0.2.0/24           │ Subnet   │
│ - NAT Gateway         │ - NAT Gateway         │          │
│ - ALB/NLB             │ - ALB/NLB             │          │
├────────────────────────┼────────────────────────┼──────────┤
│ Private Subnet         │ Private Subnet         │ Private  │
│ 10.0.11.0/24          │ 10.0.12.0/24          │ Subnet   │
│ - EKS Worker Nodes    │ - EKS Worker Nodes    │          │
│ - Application Pods    │ - Application Pods    │          │
└────────────────────────┴────────────────────────┴──────────┘
```

**AWS Documentation:** [Cluster VPC considerations](https://docs.aws.amazon.com/eks/latest/userguide/network_reqs.html)

## 📋 VPC Requirements

### Minimum Requirements
- **Subnets:** At least 2 subnets in different AZs
- **IP Addresses:** Sufficient IPs for nodes and pods
- **Internet Access:** For pulling container images
- **DNS:** DNS hostname and resolution enabled

### Recommended Configuration
- **3 Availability Zones** for high availability
- **Public and Private subnets** in each AZ
- **NAT Gateways** for outbound internet access
- **VPC Flow Logs** for network monitoring

**AWS Documentation:** [Amazon EKS VPC and subnet requirements](https://docs.aws.amazon.com/eks/latest/userguide/network_reqs.html)

## 🔧 VPC Configuration with Terraform

### Complete VPC Setup
```hcl
# VPC Configuration
resource "aws_vpc" "eks_vpc" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "eks-vpc"
    "kubernetes.io/cluster/my-cluster" = "shared"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "eks_igw" {
  vpc_id = aws_vpc.eks_vpc.id

  tags = {
    Name = "eks-igw"
  }
}

# Public Subnets
resource "aws_subnet" "public_subnets" {
  count = 3

  vpc_id                  = aws_vpc.eks_vpc.id
  cidr_block              = "10.0.${count.index + 1}.0/24"
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true

  tags = {
    Name = "eks-public-subnet-${count.index + 1}"
    "kubernetes.io/cluster/my-cluster" = "shared"
    "kubernetes.io/role/elb" = "1"
  }
}

# Private Subnets
resource "aws_subnet" "private_subnets" {
  count = 3

  vpc_id            = aws_vpc.eks_vpc.id
  cidr_block        = "10.0.${count.index + 11}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name = "eks-private-subnet-${count.index + 1}"
    "kubernetes.io/cluster/my-cluster" = "owned"
    "kubernetes.io/role/internal-elb" = "1"
  }
}

# NAT Gateways
resource "aws_eip" "nat_eips" {
  count = 3
  domain = "vpc"

  tags = {
    Name = "eks-nat-eip-${count.index + 1}"
  }
}

resource "aws_nat_gateway" "nat_gateways" {
  count = 3

  allocation_id = aws_eip.nat_eips[count.index].id
  subnet_id     = aws_subnet.public_subnets[count.index].id

  tags = {
    Name = "eks-nat-gateway-${count.index + 1}"
  }

  depends_on = [aws_internet_gateway.eks_igw]
}
```

**AWS Documentation:** [Creating a VPC for your Amazon EKS cluster](https://docs.aws.amazon.com/eks/latest/userguide/creating-a-vpc.html)

### Route Tables Configuration
```hcl
# Public Route Table
resource "aws_route_table" "public_rt" {
  vpc_id = aws_vpc.eks_vpc.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.eks_igw.id
  }

  tags = {
    Name = "eks-public-rt"
  }
}

# Private Route Tables
resource "aws_route_table" "private_rt" {
  count = 3

  vpc_id = aws_vpc.eks_vpc.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.nat_gateways[count.index].id
  }

  tags = {
    Name = "eks-private-rt-${count.index + 1}"
  }
}

# Route Table Associations
resource "aws_route_table_association" "public_rta" {
  count = 3

  subnet_id      = aws_subnet.public_subnets[count.index].id
  route_table_id = aws_route_table.public_rt.id
}

resource "aws_route_table_association" "private_rta" {
  count = 3

  subnet_id      = aws_subnet.private_subnets[count.index].id
  route_table_id = aws_route_table.private_rt[count.index].id
}
```

## 🔒 Security Groups Configuration

### Cluster Security Group
```hcl
resource "aws_security_group" "eks_cluster_sg" {
  name_prefix = "eks-cluster-sg"
  vpc_id      = aws_vpc.eks_vpc.id

  ingress {
    description = "HTTPS"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "eks-cluster-sg"
  }
}
```

### Node Security Group
```hcl
resource "aws_security_group" "eks_node_sg" {
  name_prefix = "eks-node-sg"
  vpc_id      = aws_vpc.eks_vpc.id

  ingress {
    description = "Node to node communication"
    from_port   = 0
    to_port     = 65535
    protocol    = "tcp"
    self        = true
  }

  ingress {
    description     = "Cluster API to node communication"
    from_port       = 1025
    to_port         = 65535
    protocol        = "tcp"
    security_groups = [aws_security_group.eks_cluster_sg.id]
  }

  ingress {
    description     = "Node to cluster API"
    from_port       = 443
    to_port         = 443
    protocol        = "tcp"
    security_groups = [aws_security_group.eks_cluster_sg.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "eks-node-sg"
  }
}
```

**AWS Documentation:** [Amazon EKS security group requirements](https://docs.aws.amazon.com/eks/latest/userguide/sec-group-reqs.html)

## 📊 IP Address Planning

### CIDR Block Sizing
| Cluster Size | Recommended VPC CIDR | Available IPs | Subnet Strategy |
|--------------|---------------------|---------------|-----------------|
| Small (< 100 nodes) | /20 (4,096 IPs) | 4,094 | /24 subnets |
| Medium (100-500 nodes) | /18 (16,384 IPs) | 16,382 | /22 subnets |
| Large (500+ nodes) | /16 (65,536 IPs) | 65,534 | /20 subnets |

### Pod IP Calculation
```bash
# Formula: (Instance ENIs - 1) × IPs per ENI
# Example: t3.medium
# - 3 ENIs × 6 IPs per ENI = 18 IPs
# - Minus 1 for primary IP = 17 pods per node
```

**AWS Documentation:** [Pod networking (CNI)](https://docs.aws.amazon.com/eks/latest/userguide/pod-networking.html)

## 🌐 Advanced Networking Features

### VPC CNI Configuration
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: amazon-vpc-cni
  namespace: kube-system
data:
  enable-network-policy: "true"
  enable-pod-eni: "true"
  enable-prefix-delegation: "true"
  warm-prefix-target: "1"
  warm-ip-target: "3"
```

**AWS Documentation:** [Amazon VPC CNI plugin for Kubernetes](https://docs.aws.amazon.com/eks/latest/userguide/managing-vpc-cni.html)

### Custom Networking
```yaml
# For nodes in private subnets with different CIDR
apiVersion: crd.k8s.amazonaws.com/v1alpha1
kind: ENIConfig
metadata:
  name: us-west-2a
spec:
  subnet: subnet-0123456789abcdef0
  securityGroups:
    - sg-0123456789abcdef0
```

**AWS Documentation:** [CNI custom networking](https://docs.aws.amazon.com/eks/latest/userguide/cni-custom-network.html)

## 🔄 Network Policies

### Calico Network Policies
```yaml
# Install Calico
kubectl apply -f https://raw.githubusercontent.com/aws/amazon-vpc-cni-k8s/master/config/master/calico-operator.yaml
kubectl apply -f https://raw.githubusercontent.com/aws/amazon-vpc-cni-k8s/master/config/master/calico-crs.yaml

# Example Network Policy
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

**AWS Documentation:** [Installing Calico on Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/calico.html)

## 💰 Cost Optimization

### NAT Gateway Alternatives
```hcl
# Single NAT Gateway (cost-optimized)
resource "aws_nat_gateway" "single_nat" {
  allocation_id = aws_eip.nat_eip.id
  subnet_id     = aws_subnet.public_subnets[0].id

  tags = {
    Name = "eks-single-nat-gateway"
  }
}

# NAT Instance (ultra cost-optimized)
resource "aws_instance" "nat_instance" {
  ami                    = "ami-0032ea5ae08aa27a2" # NAT AMI
  instance_type          = "t3.nano"
  subnet_id              = aws_subnet.public_subnets[0].id
  source_dest_check      = false
  vpc_security_group_ids = [aws_security_group.nat_sg.id]

  tags = {
    Name = "eks-nat-instance"
  }
}
```

### VPC Endpoints
```hcl
# S3 VPC Endpoint (Gateway)
resource "aws_vpc_endpoint" "s3" {
  vpc_id       = aws_vpc.eks_vpc.id
  service_name = "com.amazonaws.us-west-2.s3"
  
  tags = {
    Name = "eks-s3-endpoint"
  }
}

# ECR VPC Endpoints (Interface)
resource "aws_vpc_endpoint" "ecr_dkr" {
  vpc_id              = aws_vpc.eks_vpc.id
  service_name        = "com.amazonaws.us-west-2.ecr.dkr"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.private_subnets[*].id
  security_group_ids  = [aws_security_group.vpc_endpoint_sg.id]
  
  tags = {
    Name = "eks-ecr-dkr-endpoint"
  }
}
```

**AWS Documentation:** [VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)

## 📈 Monitoring and Troubleshooting

### VPC Flow Logs
```hcl
resource "aws_flow_log" "eks_vpc_flow_log" {
  iam_role_arn    = aws_iam_role.flow_log_role.arn
  log_destination = aws_cloudwatch_log_group.vpc_flow_log.arn
  traffic_type    = "ALL"
  vpc_id          = aws_vpc.eks_vpc.id
}

resource "aws_cloudwatch_log_group" "vpc_flow_log" {
  name              = "/aws/vpc/flowlogs"
  retention_in_days = 7
}
```

### Network Troubleshooting Commands
```bash
# Check node network configuration
kubectl get nodes -o wide

# Verify CNI plugin status
kubectl get daemonset aws-node -n kube-system

# Check pod networking
kubectl get pods -o wide

# Test DNS resolution
kubectl run test-pod --image=busybox --rm -it -- nslookup kubernetes.default

# Check security groups
aws ec2 describe-security-groups --group-ids sg-xxxxxxxxx
```

## 🚨 Common Networking Issues

### Pod IP Exhaustion
```bash
# Symptoms: Pods stuck in Pending state
kubectl describe pod <pod-name>

# Solutions:
# 1. Enable prefix delegation
# 2. Use larger instance types
# 3. Implement custom networking
# 4. Use Fargate for some workloads
```

### DNS Resolution Issues
```bash
# Check CoreDNS pods
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Test DNS resolution
kubectl run test-dns --image=busybox --rm -it -- nslookup google.com

# Check DNS configuration
kubectl get configmap coredns -n kube-system -o yaml
```

### Load Balancer Issues
```bash
# Check AWS Load Balancer Controller
kubectl get deployment aws-load-balancer-controller -n kube-system

# Verify service annotations
kubectl describe service <service-name>

# Check ingress status
kubectl describe ingress <ingress-name>
```

## 📚 Best Practices

### Network Security
- **Use private subnets** for worker nodes
- **Implement network policies** for pod-to-pod communication
- **Enable VPC Flow Logs** for monitoring
- **Use security groups** as firewalls

### Performance Optimization
- **Enable prefix delegation** for better IP utilization
- **Use placement groups** for high-performance computing
- **Optimize instance types** for network performance
- **Consider enhanced networking** for high throughput

### Cost Management
- **Use single NAT Gateway** for non-production
- **Implement VPC endpoints** to reduce data transfer costs
- **Right-size subnets** to avoid IP waste
- **Monitor data transfer** costs between AZs

## 🔗 Additional Resources

### AWS Documentation
- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/)
- [EKS Networking Best Practices](https://aws.github.io/aws-eks-best-practices/networking/)
- [VPC CNI Troubleshooting](https://docs.aws.amazon.com/eks/latest/userguide/troubleshooting.html#troubleshoot-cni)

### Tools and Utilities
- [VPC Reachability Analyzer](https://docs.aws.amazon.com/vpc/latest/reachability/)
- [AWS VPC CNI Metrics Helper](https://docs.aws.amazon.com/eks/latest/userguide/cni-metrics-helper.html)
- [kubectl network policy recipes](https://github.com/ahmetb/kubernetes-network-policy-recipes)

---

**Next Steps:**
- [IAM Roles and Policies](IAM-Roles-and-Policies) - Configure security and permissions
- [EKS Cluster Creation](EKS-Cluster-Creation) - Deploy your cluster
- [Security Hardening](Pod-Security-Standards) - Implement security best practices