# EKS Architecture Overview

Understanding Amazon EKS architecture, components, and design patterns.

## 🏗️ EKS Architecture Components

### Control Plane (Managed by AWS)
```
┌─────────────────────────────────────────────────────────────┐
│                    AWS Managed Control Plane               │
├─────────────────┬─────────────────┬─────────────────────────┤
│   API Server    │      etcd       │    Controller Manager   │
│   (Multi-AZ)    │   (Multi-AZ)    │      (Multi-AZ)         │
└─────────────────┴─────────────────┴─────────────────────────┘
```

**AWS Documentation:** [Amazon EKS control plane](https://docs.aws.amazon.com/eks/latest/userguide/clusters.html)

### Data Plane (Your Responsibility)
```
┌─────────────────────────────────────────────────────────────┐
│                      Worker Nodes                          │
├─────────────────┬─────────────────┬─────────────────────────┤
│   EC2 Instances │   Fargate Pods  │    Self-Managed         │
│   (Managed)     │   (Serverless)  │    Node Groups          │
└─────────────────┴─────────────────┴─────────────────────────┘
```

**AWS Documentation:** [Amazon EKS nodes](https://docs.aws.amazon.com/eks/latest/userguide/eks-compute.html)

## 🌐 Network Architecture

### Standard VPC Layout
```
┌─────────────────────────────────────────────────────────────┐
│                    VPC (10.0.0.0/16)                       │
├─────────────────────────────────────────────────────────────┤
│  Availability Zone A    │    Availability Zone B            │
├─────────────────────────┼───────────────────────────────────┤
│ Public Subnet           │ Public Subnet                     │
│ (10.0.1.0/24)          │ (10.0.2.0/24)                    │
│ - NAT Gateway          │ - NAT Gateway                     │
│ - Load Balancers       │ - Load Balancers                  │
├─────────────────────────┼───────────────────────────────────┤
│ Private Subnet          │ Private Subnet                    │
│ (10.0.11.0/24)         │ (10.0.12.0/24)                   │
│ - Worker Nodes         │ - Worker Nodes                    │
│ - Application Pods     │ - Application Pods                │
└─────────────────────────┴───────────────────────────────────┘
```

**AWS Documentation:** [Cluster VPC considerations](https://docs.aws.amazon.com/eks/latest/userguide/network_reqs.html)

### Security Groups Flow
```
Internet → ALB Security Group → Node Security Group → Pod Security Group
    ↓              ↓                      ↓                    ↓
  Port 80/443   Port 30000-32767    All traffic from ALB   App-specific
```

**AWS Documentation:** [Amazon EKS security group requirements](https://docs.aws.amazon.com/eks/latest/userguide/sec-group-reqs.html)

## 🔧 Compute Options

### 1. Managed Node Groups
- **Pros:** Fully managed, automatic updates, spot instance support
- **Cons:** Less customization, AWS-managed AMI only
- **Use Case:** Standard workloads, production environments

```yaml
managedNodeGroups:
  - name: managed-nodes
    instanceType: t3.medium
    minSize: 1
    maxSize: 10
    desiredCapacity: 3
```

**AWS Documentation:** [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html)

### 2. Self-Managed Node Groups
- **Pros:** Full control, custom AMIs, advanced configurations
- **Cons:** Manual management, more operational overhead
- **Use Case:** Custom requirements, specialized workloads

**AWS Documentation:** [Self-managed nodes](https://docs.aws.amazon.com/eks/latest/userguide/worker.html)

### 3. AWS Fargate
- **Pros:** Serverless, no node management, automatic scaling
- **Cons:** Limited customization, higher cost per pod
- **Use Case:** Batch jobs, microservices, development environments

```yaml
fargateProfiles:
  - name: fp-default
    selectors:
      - namespace: default
      - namespace: kube-system
```

**AWS Documentation:** [AWS Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html)

## 🔌 Essential Add-ons

### Core Add-ons (AWS Managed)
- **VPC CNI** - Pod networking
- **CoreDNS** - DNS resolution
- **kube-proxy** - Network proxy
- **EBS CSI Driver** - Persistent storage

**AWS Documentation:** [Amazon EKS add-ons](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html)

### Additional Add-ons
- **AWS Load Balancer Controller** - Ingress and load balancing
- **Cluster Autoscaler** - Automatic node scaling
- **Metrics Server** - Resource metrics
- **AWS Node Termination Handler** - Graceful spot termination

## 🛡️ Security Architecture

### Identity and Access Management
```
┌─────────────────────────────────────────────────────────────┐
│                    IAM Integration                          │
├─────────────────┬─────────────────┬─────────────────────────┤
│   Cluster IAM   │   Node IAM      │    Pod IAM              │
│   Service Role  │   Instance Role │    (IRSA)               │
└─────────────────┴─────────────────┴─────────────────────────┘
```

**AWS Documentation:** [Service accounts](https://docs.aws.amazon.com/eks/latest/userguide/service-accounts.html)

### Pod Security Standards
- **Privileged** - Unrestricted policy
- **Baseline** - Minimally restrictive policy
- **Restricted** - Heavily restricted policy

**AWS Documentation:** [Pod security policy](https://docs.aws.amazon.com/eks/latest/userguide/pod-security-policy.html)

## 📊 Monitoring and Logging

### CloudWatch Integration
```
┌─────────────────────────────────────────────────────────────┐
│                    CloudWatch                              │
├─────────────────┬─────────────────┬─────────────────────────┤
│   Container     │   Control Plane │    Application          │
│   Insights      │   Logs          │    Logs                 │
└─────────────────┴─────────────────┴─────────────────────────┘
```

**AWS Documentation:** [Logging and monitoring](https://docs.aws.amazon.com/eks/latest/userguide/logging-monitoring.html)

### Prometheus Stack (Optional)
- **Prometheus** - Metrics collection
- **Grafana** - Visualization
- **AlertManager** - Alerting
- **Node Exporter** - Node metrics

## 🔄 High Availability Design

### Multi-AZ Deployment
```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│       AZ-A      │  │       AZ-B      │  │       AZ-C      │
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ Control Plane   │  │ Control Plane   │  │ Control Plane   │
│ Worker Nodes    │  │ Worker Nodes    │  │ Worker Nodes    │
│ Applications    │  │ Applications    │  │ Applications    │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

**AWS Documentation:** [Amazon EKS cluster endpoint access control](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html)

### Disaster Recovery Patterns
- **Backup and Restore** - Regular etcd backups
- **Pilot Light** - Minimal standby environment
- **Warm Standby** - Scaled-down replica
- **Multi-Site Active/Active** - Full redundancy

## 💰 Cost Architecture

### Cost Components
- **Control Plane:** $0.10/hour per cluster
- **Worker Nodes:** EC2 instance costs
- **Data Transfer:** Cross-AZ and internet traffic
- **Storage:** EBS volumes and snapshots
- **Load Balancers:** ALB/NLB costs

**AWS Documentation:** [Amazon EKS pricing](https://aws.amazon.com/eks/pricing/)

### Cost Optimization Strategies
```
┌─────────────────────────────────────────────────────────────┐
│                Cost Optimization                           │
├─────────────────┬─────────────────┬─────────────────────────┤
│   Spot          │   Right-sizing  │    Reserved             │
│   Instances     │   Resources     │    Instances            │
│   (90% savings) │   (30% savings) │    (60% savings)        │
└─────────────────┴─────────────────┴─────────────────────────┘
```

## 🚀 Deployment Patterns

### Blue-Green Deployment
```
┌─────────────────┐    ┌─────────────────┐
│   Blue Cluster  │    │  Green Cluster  │
│   (Current)     │───▶│   (New)         │
│   Version 1.0   │    │   Version 2.0   │
└─────────────────┘    └─────────────────┘
```

### Rolling Updates
```
┌─────────────────────────────────────────────────────────────┐
│                Single Cluster                              │
├─────────────────┬─────────────────┬─────────────────────────┤
│   Old Pods      │   New Pods      │    Traffic Split        │
│   (Draining)    │   (Starting)    │    (Gradual)            │
└─────────────────┴─────────────────┴─────────────────────────┘
```

## 📚 Architecture Best Practices

### Cluster Design
- **One cluster per environment** (dev, staging, prod)
- **Multiple node groups** for different workload types
- **Separate namespaces** for application isolation
- **Resource quotas** to prevent resource exhaustion

### Network Design
- **Private subnets** for worker nodes
- **Public subnets** for load balancers only
- **Network policies** for pod-to-pod communication
- **Service mesh** for advanced traffic management

### Security Design
- **Least privilege** IAM policies
- **Pod security standards** enforcement
- **Network segmentation** with security groups
- **Secrets management** with AWS Secrets Manager

## 🔗 Related AWS Services

### Compute and Storage
- **EC2** - Worker node instances
- **EBS** - Persistent storage
- **EFS** - Shared file storage
- **ECR** - Container registry

### Networking
- **VPC** - Virtual private cloud
- **ALB/NLB** - Load balancing
- **Route 53** - DNS management
- **CloudFront** - Content delivery

### Security and Monitoring
- **IAM** - Identity and access management
- **KMS** - Key management
- **CloudWatch** - Monitoring and logging
- **CloudTrail** - API auditing

**AWS Documentation:** [Amazon EKS integrations](https://docs.aws.amazon.com/eks/latest/userguide/eks-integrations.html)

---

**Next Steps:** 
- [Prerequisites](Prerequisites) - Set up required tools and permissions
- [Quick Start Guide](Quick-Start-Guide) - Deploy your first cluster
- [VPC Configuration](VPC-Configuration) - Design your network architecture