# Terraform AWS EC2 Basic

A beginner-friendly **Terraform practice project** that provisions a basic **AWS EC2 instance** and a **Security Group**.

This project is useful for learning the core Terraform workflow:

- `terraform init`
- `terraform plan`
- `terraform apply`
- `terraform output`
- `terraform destroy`

---

## Project Overview

This project creates:

- 1 **EC2 instance**
- 1 **Security Group**
- **SSH access** on port `22` from your IP
- **HTTP access** on port `80` from anywhere
- Terraform outputs for:
  - `instance_id`
  - `public_ip`

It is designed as a small practice project before moving to larger infrastructure projects like a **3-tier application on AWS using Terraform**.

---

## Tech Stack

- **Terraform**
- **AWS**
- **EC2**
- **Security Groups**

---

## Project Structure

```text
terraform-aws-ec2-basic/
├── provider.tf
├── variables.tf
├── main.tf
├── outputs.tf
├── terraform.tfvars
└── README.md
```

---

## Files Explanation

### `provider.tf`
Defines the AWS provider and selected region.

### `variables.tf`
Defines reusable input variables such as:
- AWS region
- instance type
- instance name
- allowed SSH IP

### `main.tf`
Contains the main infrastructure resources:
- AWS Security Group
- AWS EC2 instance

### `outputs.tf`
Displays important output values after deployment:
- instance ID
- public IP

### `terraform.tfvars`
Stores the actual values for the variables used in this project.

---

## Resources Created

### 1. Security Group
Allows:
- **SSH (22)** from your IP only
- **HTTP (80)** from anywhere

### 2. EC2 Instance
Creates a basic EC2 instance using the selected AMI and instance type.

---

## Variables Used

Example values:

```hcl
aws_region     = "us-east-1"
instance_type  = "t2.micro"
instance_name  = "terraform-basic-ec2"
allowed_ssh_ip = "YOUR_IP/32"
```

---

## Outputs

After applying the Terraform configuration, you can view:

- **EC2 instance ID**
- **EC2 public IP**

Run:

```bash
terraform output
```

---

## How to Run This Project

### 1. Initialize Terraform

```bash
terraform init
```

### 2. Preview the execution plan

```bash
terraform plan
```

### 3. Create the infrastructure

```bash
terraform apply
```

Type:

```text
yes
```

### 4. View created outputs

```bash
terraform output
```

### 5. Destroy the infrastructure when finished

```bash
terraform destroy
```

Type:

```text
yes
```

---

## What I Learned

Through this project, I practiced:

- configuring the **AWS provider**
- writing **Terraform resources**
- using **variables**
- using **outputs**
- provisioning AWS resources with Terraform
- understanding the Terraform lifecycle:
  - init
  - plan
  - apply
  - destroy

---

## Future Improvements

This is a basic practice project. Future improvements can include:

- using a dynamic AMI lookup
- creating key pairs with Terraform
- using modules
- adding Elastic IP
- creating a custom VPC
- building a full 3-tier architecture with Terraform

---

## Author

**Shehroz Amjad**  
DevOps | Cloud | Terraform
