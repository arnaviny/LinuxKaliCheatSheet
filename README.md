
# Terraform Project for Full Stack Application on AWS

This project sets up the infrastructure for a Full Stack application (Frontend, Backend, and PostgreSQL database) on AWS using Terraform.

## Project Structure

```
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── iam/
│   └── iam.tf
├── vpc/
│   └── vpc.tf
├── ec2/
│   ├── backend.tf
│   ├── frontend.tf
│   └── scripts/
│       ├── backend.sh
│       └── frontend.sh
├── rds/
│   └── rds.tf
```

## Prerequisites

- **Terraform**: Install Terraform from [terraform.io](https://www.terraform.io/downloads.html)
- **AWS CLI**: Install AWS CLI from [aws.amazon.com](https://aws.amazon.com/cli/)
- **AWS Account**: Ensure you have an AWS account and appropriate permissions to create resources.
- **SSH Key Pair**: Create an SSH Key Pair in the AWS Console and download the `.pem` file.

## Setup Instructions

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/terraform-project.git
   cd terraform-project
   ```

2. **Configure AWS CLI**:
   ```bash
   aws configure
   ```
   Enter your AWS Access Key, Secret Key, region, and output format.

3. **Update `terraform.tfvars` with your variables**:
   Edit the `terraform.tfvars` file with your AWS region, key pair name, and database password:
   ```hcl
   aws_region = "us-west-2"
   key_name = "your-key-pair"
   db_password = "mypassword"
   ```

4. **Initialize Terraform**:
   ```bash
   terraform init
   ```

5. **Plan the infrastructure**:
   ```bash
   terraform plan
   ```
   This will show you the resources that will be created.

6. **Apply the infrastructure**:
   ```bash
   terraform apply
   ```
   Type `yes` when prompted to confirm.

## Modules and Scripts

### IAM Module

Located in `iam/iam.tf`, this module sets up the IAM role for the EC2 instances.

### VPC Module

Located in `vpc/vpc.tf`, this module sets up the VPC, subnets, and security groups.

### EC2 Module

Located in `ec2/`, this module sets up the EC2 instances for the backend and frontend. The scripts for each instance are located in `ec2/scripts/`.

#### Backend Script

Located in `ec2/scripts/backend.sh`, this script sets up the backend server.

#### Frontend Script

Located in `ec2/scripts/frontend.sh`, this script sets up the frontend server.

### RDS Module

Located in `rds/rds.tf`, this module sets up the RDS PostgreSQL instance.

## Outputs

The `outputs.tf` file defines the outputs of the Terraform run, including the public IPs of the backend and frontend instances and the RDS endpoint.

## Monitoring and Alerts

For monitoring and alerts, consider setting up AWS CloudWatch. You can create CloudWatch alarms for CPU utilization, memory usage, and other metrics, and configure them to send notifications via AWS SNS.

## Cleanup

To delete all the resources created by Terraform:
```bash
terraform destroy
```
Type `yes` when prompted to confirm.

## Contributions

Feel free to fork this repository and submit pull requests. Contributions are welcome!

## License

This project is licensed under the MIT License.
