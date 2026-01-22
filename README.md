# AWS Infrastructure as Code with Terraform

This repository contains a modular Terraform configuration to provision a complete AWS infrastructure including networking, storage, compute, container services, and Kubernetes orchestration. The infrastructure follows best practices for reusability, maintainability, and scalability.

## 📋 Project Overview

This Terraform project provisions the following AWS resources:

### **Networking Infrastructure**
- VPC with public, private, and intra subnets across multiple availability zones
- Internet Gateway (IGW) for public internet access
- NAT Gateway for private subnet outbound connectivity
- Public and private route tables with proper routing configuration

### **Storage & Access Management**
- Private S3 bucket with public access blocked
- IAM role with full S3 access policy
- EC2 instance profile for role attachment

### **Compute Resources**
- EC2 instance deployed in the VPC with IAM role attached
- Security group with SSH access configuration
- Support for custom AMI and instance types

### **Container Services**
- Elastic Container Registry (ECR) for Docker image storage
- Amazon EKS cluster using the official Terraform AWS modules
- Managed node groups with auto-scaling (SPOT instances for cost optimization)
- Core add-ons: CoreDNS, kube-proxy, VPC-CNI

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        AWS Account                       │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌──────────────────────────────────────────────┐       │
│  │              VPC (10.0.0.0/16)               │       │
│  │                                               │       │
│  │  ┌──────────────────────────────────────┐   │       │
│  │  │  Public Subnets                      │   │       │
│  │  │  ├─ 10.0.1.0/24 (AZ-1)             │   │       │
│  │  │  ├─ 10.0.2.0/24 (AZ-2)             │   │       │
│  │  │  └─ EC2 Instance                    │   │       │
│  │  └──────────────────────────────────────┘   │       │
│  │           ↓ (IGW)                           │       │
│  │  ┌──────────────────────────────────────┐   │       │
│  │  │  Private Subnets                     │   │       │
│  │  │  ├─ 10.0.3.0/24 (AZ-1)             │   │       │
│  │  │  └─ 10.0.4.0/24 (AZ-2)             │   │       │
│  │  │     └─ NAT Gateway (Outbound)       │   │       │
│  │  └──────────────────────────────────────┘   │       │
│  │                                               │       │
│  │  ┌──────────────────────────────────────┐   │       │
│  │  │  Intra Subnets (Control Plane)      │   │       │
│  │  │  ├─ 10.0.5.0/24 (AZ-1)             │   │       │
│  │  │  └─ 10.0.6.0/24 (AZ-2)             │   │       │
│  │  └──────────────────────────────────────┘   │       │
│  └──────────────────────────────────────────────┘       │
│                                                           │
│  ┌──────────────────┐  ┌──────────────┐                │
│  │  S3 Bucket       │  │  ECR         │                │
│  │  (Private)       │  │  Repository  │                │
│  └──────────────────┘  └──────────────┘                │
│                                                           │
│  ┌──────────────────────────────────────────┐           │
│  │  EKS Cluster                             │           │
│  │  ├─ Managed Node Group (2x t2.medium)   │           │
│  │  │  └─ SPOT instances for cost savings  │           │
│  │  └─ Add-ons: CoreDNS, kube-proxy, VPC-CNI│          │
│  └──────────────────────────────────────────┘           │
└─────────────────────────────────────────────────────────┘
```

## 📁 Directory Structure

```
terraform/
├── README.md                      # This file
├── provider.tf                    # AWS provider configuration
├── modules/
│   ├── network/                   # Networking module
│   │   ├── main.tf               # VPC, Subnets, IGW, NAT Gateway
│   │   ├── variables.tf          # Input variables
│   │   └── outputs.tf            # Output values
│   ├── ec2/                       # EC2 compute module
│   │   ├── main.tf               # EC2 instance and security group
│   │   ├── variables.tf          # Input variables
│   │   └── outputs.tf            # Output values
│   ├── iam/                       # IAM role and policy module
│   │   ├── main.tf               # IAM role, policy, attachment
│   │   └── outputs.tf            # Output values
│   ├── s3/                        # S3 storage module
│   │   ├── main.tf               # S3 bucket and access block
│   │   └── variables.tf          # Input variables
│   └── ecr/                       # Container registry module
│       ├── main.tf               # ECR repository
│       └── variables.tf          # Input variables
└── eks/                           # EKS cluster configuration
    ├── eks.tf                    # EKS cluster and node groups
    ├── variable.tf               # Input variables
    ├── versions.tf               # Provider versions
    └── provider.tf               # AWS provider
```

## 🚀 Prerequisites

Before deploying this infrastructure, ensure you have:

1. **AWS Account**: An active AWS account with appropriate permissions
2. **Terraform**: Version >= 1.0 installed
   ```bash
   terraform --version
   ```
3. **AWS CLI**: Configured with valid credentials
   ```bash
   aws configure
   ```
4. **kubectl**: For managing EKS cluster (optional, for post-deployment)
   ```bash
   kubectl version --client
   ```

## 🔧 Configuration

### Default Values

The infrastructure uses sensible defaults but can be customized:

| Component | Default Value | Location |
|-----------|---------------|----------|
| **Region** | ap-south-1 | `eks/variable.tf` |
| **VPC CIDR** | 10.0.0.0/16 | `eks/variable.tf` |
| **Public Subnets** | 10.0.1.0/24, 10.0.2.0/24 | `eks/variable.tf` |
| **Private Subnets** | 10.0.3.0/24, 10.0.4.0/24 | `eks/variable.tf` |
| **Intra Subnets** | 10.0.5.0/24, 10.0.6.0/24 | `eks/variable.tf` |
| **EKS Cluster Name** | node-api-Cluster-V1 | `eks/variable.tf` |
| **Node Group Instance Type** | t2.medium | `eks/eks.tf` |
| **Node Group Size** | Min: 2, Max: 3, Desired: 2 | `eks/eks.tf` |
| **Node Group Capacity Type** | SPOT | `eks/eks.tf` |

## 📝 Module Details

### 1. Network Module (`modules/network/`)

Creates the VPC and networking infrastructure.

**Key Resources:**
- VPC with configurable CIDR block
- Public subnets across availability zones
- Private subnets for compute workloads
- Internet Gateway for public internet access
- NAT Gateway for private subnet outbound connectivity
- Route tables and associations

**Usage:**
```hcl
module "vpc" {
  source = "./modules/network"
  
  region                = var.aws_region
  cidr_block           = "10.0.0.0/16"
  public_subnet_cidr   = "10.0.1.0/24"
  private_subnet_cidr  = "10.0.2.0/24"
  subnet_count         = 2
  subnet_name_prefix   = "terraform"
}
```

### 2. IAM Module (`modules/iam/`)

Creates IAM role with S3 access policy.

**Key Resources:**
- EC2 service role
- S3 full access policy
- Role-policy attachment

**Usage:**
```hcl
module "iam" {
  source = "./modules/iam"
}
```

**Outputs:**
- `role_name`: Name of the created IAM role

### 3. S3 Module (`modules/s3/`)

Creates a private S3 bucket for storage.

**Key Resources:**
- S3 bucket
- Public access block (all blocked for security)

**Variables:**
- `bucket_name`: Name of the S3 bucket (must be globally unique)

**Usage:**
```hcl
module "s3" {
  source = "./modules/s3"
  
  bucket_name = "my-unique-bucket-name-${data.aws_caller_identity.current.account_id}"
}
```

### 4. EC2 Module (`modules/ec2/`)

Launches EC2 instance with IAM role attachment.

**Key Resources:**
- EC2 instance
- Security group with SSH access
- IAM instance profile

**Variables:**
- `instance_name`: Name for the EC2 instance
- `ami_id`: AMI ID (required)
- `instance_type`: Instance type (default: t2.micro)
- `subnet_id`: Subnet ID for instance placement
- `vpc_id`: VPC ID for security group
- `iam_role_name`: IAM role to attach
- `key_pair_name`: SSH key pair name

**Usage:**
```hcl
module "ec2" {
  source = "./modules/ec2"
  
  instance_name   = "app-server"
  ami_id          = "ami-xxxxxxxxx"  # Ubuntu 20.04 in ap-south-1
  instance_type   = "t2.micro"
  subnet_id       = module.vpc.public_subnet_id
  vpc_id          = module.vpc.vpc_id
  iam_role_name   = module.iam.role_name
  key_pair_name   = "my-keypair"
}
```

### 5. ECR Module (`modules/ecr/`)

Creates Elastic Container Registry for Docker images.

**Key Resources:**
- ECR repository

**Variables:**
- `repository_name`: Name of the ECR repository

**Usage:**
```hcl
module "ecr" {
  source = "./modules/ecr"
  
  repository_name = "my-app"
}
```

### 6. EKS Module (`eks/`)

Provisions a managed Kubernetes cluster using the official AWS Terraform module.

**Key Resources:**
- EKS cluster
- Managed node groups with auto-scaling
- Cluster add-ons (CoreDNS, kube-proxy, VPC-CNI)

**Configuration Highlights:**
- **Cluster Add-ons**: Automatically updated to latest versions
- **Node Groups**: SPOT instances for cost optimization
- **Security**: Public access enabled for cluster endpoint
- **Networking**: Uses private subnets for nodes, intra subnets for control plane

**Usage:**
The EKS cluster is deployed separately in the `eks/` directory. See the EKS section below.

## 🚀 Deployment Steps

### Step 1: Initialize Terraform

```bash
cd /path/to/terraform
terraform init
```

This initializes the working directory and downloads necessary provider plugins and modules.

### Step 2: Validate Configuration

```bash
terraform validate
```

Checks the syntax and consistency of Terraform files.

### Step 3: Plan Deployment

```bash
terraform plan -out=tfplan
```

Generates an execution plan showing all resources that will be created. Review carefully before proceeding.

### Step 4: Apply Configuration

```bash
terraform apply tfplan
```

Executes the plan and creates all AWS resources.

### Step 5: Verify Deployment

```bash
# Get Terraform outputs
terraform output

# Verify EKS cluster
aws eks describe-cluster --name node-api-Cluster-V1 --region ap-south-1

# Configure kubectl
aws eks update-kubeconfig --name node-api-Cluster-V1 --region ap-south-1

# Check cluster nodes
kubectl get nodes
```

## 📤 Outputs

After deployment, Terraform will output important information:

```hcl
# EKS Cluster Endpoint
eks_cluster_endpoint = "https://xxx.eks.ap-south-1.amazonaws.com"

# EKS Cluster Security Group
eks_cluster_security_group = "sg-xxxxxxxxx"

# VPC ID
vpc_id = "vpc-xxxxxxxxx"

# Public Subnet IDs
public_subnet_ids = ["subnet-xxxxxxxxx", "subnet-yyyyyyyyy"]

# Private Subnet IDs
private_subnet_ids = ["subnet-zzzzzzzzz", "subnet-wwwwwwwww"]
```

## 🔐 Security Best Practices

This infrastructure implements several security best practices:

1. **Private S3 Bucket**: All public access is blocked
2. **NAT Gateway**: Private subnets route outbound traffic through NAT
3. **Security Groups**: Restrictive ingress rules (SSH access configurable)
4. **IAM Roles**: Least privilege principle with specific service permissions
5. **EKS Cluster**: Uses VPC-CNI for pod-to-pod networking security
6. **SPOT Instances**: Cost optimization without compromising security

## 💰 Cost Optimization

The infrastructure is designed with cost efficiency in mind:

- **SPOT Instances**: EKS nodes run on SPOT instances (up to 70% savings)
- **Auto-scaling**: Node groups scale between 2-3 instances based on demand
- **t2.medium Instances**: Burstable instances for variable workloads
- **Shared NAT Gateway**: Single NAT Gateway handles all private subnet traffic

**Estimated Monthly Cost (ap-south-1):**
- EKS Control Plane: ~$73
- EKS Nodes (2x t2.medium SPOT): ~$20-30
- NAT Gateway: ~$32
- S3 (minimal storage): ~$0.23
- **Total Estimate: ~$125-135/month**

## 🛠️ Customization

### Changing Region

Edit `eks/variable.tf`:
```hcl
variable "aws_region" {
  description = "aws region"
  default     = "us-east-1"  # Change this
}
```

### Scaling Node Groups

Edit `eks/eks.tf`:
```hcl
eks_managed_node_groups = {
  bankapp-ng = {
    min_size     = 3      # Change minimum size
    max_size     = 5      # Change maximum size
    desired_size = 4      # Change desired size
    instance_types = ["t2.large"]  # Change instance type
  }
}
```

### Adding Custom Tags

Edit `eks/variable.tf`:
```hcl
variable "tags" {
  default = {
    Project     = "MyProject"
    Environment = "Production"
    Team        = "DevOps"
  }
}
```

## 🔄 Updating Infrastructure

After making changes, follow these steps:

```bash
# Validate changes
terraform validate

# Plan changes
terraform plan -out=tfplan

# Review the plan output carefully

# Apply changes
terraform apply tfplan
```

## 🗑️ Cleanup

To destroy all resources and stop incurring charges:

```bash
# Show what will be destroyed
terraform plan -destroy

# Destroy all resources
terraform destroy
```

**Note:** This will delete all resources including the S3 bucket and EKS cluster. Ensure no critical data is stored.

## 🐛 Troubleshooting

### Issue: "Timeout waiting for cluster to become available"
**Solution:** EKS cluster creation typically takes 10-15 minutes. Wait and check cluster status:
```bash
aws eks describe-cluster --name node-api-Cluster-V1 --region ap-south-1
```

### Issue: "AMI not found"
**Solution:** The AMI ID might not exist in your region. Find the correct AMI:
```bash
aws ec2 describe-images --owners 099720109477 --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-focal-20.04-amd64-server-*" --query "Images[*].ImageId" --region ap-south-1
```

### Issue: "InvalidParameterException: Cluster name must be valid"
**Solution:** Cluster names must be 1-100 characters and contain only alphanumeric characters and hyphens.

### Issue: "Access Denied" when running AWS CLI
**Solution:** Ensure your AWS credentials are configured:
```bash
aws configure
aws sts get-caller-identity  # Verify credentials
```

### Issue: "Subnet error when creating EKS"
**Solution:** Ensure subnets are properly tagged. Add tags to subnets in the network module:
```hcl
tags = merge(
  var.tags,
  {
    "kubernetes.io/cluster/${var.name}" = "shared"
  }
)
```

## 📚 Additional Resources

- [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [EKS Terraform Module](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws)
- [AWS EKS Best Practices](https://aws.github.io/aws-eks-best-practices/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

## 🤝 Contributing

To improve this infrastructure:

1. Test changes in a development environment
2. Document any new variables or resources
3. Follow Terraform naming conventions
4. Add comments for complex configurations

## 📋 Checklist

Before deploying to production:

- [ ] Update region to your desired AWS region
- [ ] Customize VPC CIDR blocks if needed
- [ ] Create and configure SSH key pair in AWS
- [ ] Review security group rules for SSH access
- [ ] Update S3 bucket name (must be globally unique)
- [ ] Review IAM policies for least privilege
- [ ] Test in a staging environment first
- [ ] Set up CloudWatch monitoring (optional)
- [ ] Configure backup strategies for S3
- [ ] Document any customizations made

## ⚙️ Common Operations

### Get EKS Cluster Credentials
```bash
aws eks update-kubeconfig --name node-api-Cluster-V1 --region ap-south-1
```

### Deploy an Application to EKS
```bash
kubectl apply -f deployment.yaml
```

### View EKS Cluster Status
```bash
kubectl cluster-info
kubectl get nodes
kubectl get pods -A
```

### Scale Node Group
```bash
# Update desired_size in eks/eks.tf and run
terraform apply
```

### Push Docker Image to ECR
```bash
# Authenticate Docker with ECR
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin $ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com

# Tag and push image
docker tag myapp:latest $ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/myapp:latest
docker push $ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/myapp:latest
```

