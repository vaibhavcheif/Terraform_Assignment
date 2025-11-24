# AWS Terraform Assignment

This repository contains a small Terraform configuration that provisions a basic AWS environment: a VPC, public and private subnets, an internet gateway and route, a security group, an EC2 web server (running Apache), and a MySQL RDS instance.

**Project Overview**
- **Purpose:**: Demonstrate provisioning a simple web server + private RDS using Terraform.
- **Region:**: Default is `ap-south-1` (see `variables.tf`).
- **Main files:**: `main.tf`, `variables.tf`, `outputs.tf`, `terraform.tfvars` (optional).

**What this creates**
- **VPC**: `aws_vpc.main` with CIDR `10.0.0.0/16`.
- **Subnets**: One public (`10.0.1.0/24`) and two private subnets (`10.0.2.0/24`, `10.0.3.0/24`).
- **Internet Gateway & Route**: Public subnet route to the internet.
- **Security Group**: Allows SSH (22) and HTTP (80) from anywhere, and all outbound traffic.
- **EC2**: `t2.micro` Ubuntu instance running Apache (user-data installs and starts apache2).
- **RDS**: MySQL 8.0 single-AZ instance in the private subnets (20 GiB storage).

**Prerequisites**
- **Terraform**: Install Terraform v1.x (or latest stable).
- **AWS credentials**: Configure AWS access via environment variables, shared credentials file, or AWS CLI profile.

**Quick start (PowerShell)**
1. Initialize the working directory:

```powershell
terraform init
```

2. Validate and format (optional):

```powershell
terraform fmt
terraform validate
```

3. Review changes and apply:

```powershell
terraform plan -out=tfplan
terraform apply tfplan
```

4. Retrieve outputs (example):

```powershell
terraform output ec2_public_ip
terraform output rds_endpoint
```

5. Tear down when finished:

```powershell
terraform destroy
```

**Important security notes**
- **Hard-coded password:**: The RDS password is currently in `main.tf`. Do NOT commit real secrets. Replace with a sensitive variable or a secrets manager.
- **SSH access:**: The security group allows SSH from `0.0.0.0/0`. For safety, restrict SSH to your IP (e.g. `x.x.x.x/32`) or use a bastion host.
- **Public RDS:**: The RDS is configured `publicly_accessible = false` (private). Access RDS from within the VPC (for example, SSH into the EC2 and connect from there).
- **Final snapshot:**: `skip_final_snapshot = true` is set. This will NOT create a final snapshot on destroy — be careful if you need to preserve data.

**Suggested improvements**
- Move DB password into a `variable` marked `sensitive = true` and provide it via `terraform.tfvars` or environment variables.
- Create separate security groups for web and DB; allow DB access only from the web server security group.
- Use an `aws_ami` data source to select the latest official Ubuntu AMI instead of a hard-coded AMI id.
- Consider enabling `multi_az = true` for RDS in production and disabling `skip_final_snapshot` to keep backups.

**Where to look in the code**
- `main.tf` — resource definitions (VPC, subnets, IGW, route table, SG, EC2, RDS).
- `variables.tf` — variable definitions (region default).
- `outputs.tf` — outputs for EC2 IP and RDS endpoint.

**Contact / Next steps**
- If you want, I can:
  - Move the DB password into a sensitive variable and update `main.tf`/`variables.tf`.
  - Add a dedicated RDS security group and tighten SSH rules.
  - Replace the hard-coded AMI with a data source lookup.

Add this file to your repository root and commit to your GitHub repo.
