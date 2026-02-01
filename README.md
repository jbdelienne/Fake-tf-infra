# Fake Terraform Infrastructure

Test repository for InfraScope with realistic AWS infrastructure.

## Structure

- `main.tf` - Main configuration
- `variables.tf` - Variable definitions
- `outputs.tf` - Output values
- `modules/` - Reusable modules
  - `vpc/` - VPC and networking
  - `compute/` - ALB, ASG, EC2
  - `database/` - RDS PostgreSQL
- `environments/` - Environment-specific configs

## Resources

~40-50 AWS resources including:
- VPC with public/private subnets across multiple AZs
- Application Load Balancer
- Auto Scaling Group with EC2 instances
- RDS PostgreSQL database
- S3 bucket with CloudFront distribution
- Security groups and networking

## Usage

```bash
# Dev environment
terraform plan -var-file="environments/dev.tfvars"

# Prod environment
terraform plan -var-file="environments/prod.tfvars"
