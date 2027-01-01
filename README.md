![AWS EC2 with Terraform — a cloud above three blocks](docs/cover.jpg)

# AWS EC2 with Terraform

[![Checks](https://github.com/christalselvin/terraform-aws-infrastructure/actions/workflows/checks.yml/badge.svg)](https://github.com/christalselvin/terraform-aws-infrastructure/actions/workflows/checks.yml)

A personal Infrastructure as Code lab for reading a Terraform plan and understanding how an EC2 resource connects to outputs. The example targets `ap-south-1` and defines one `t3.micro` instance.

![AWS region and instance type feed the EC2 resource definition, with instance ID and public IP as outputs.](docs/workflow.svg)

## Explore the configuration

| File | Purpose |
| --- | --- |
| [provider.tf](provider.tf) | AWS region |
| [main.tf](main.tf) | EC2 image ID, instance type and Name tag |
| [variables.tf](variables.tf) | Instance type input with a t3.micro default. |
| [output.tf](output.tf) | Instance ID and public IP, when assigned |

## Validate without creating infrastructure

Install Terraform and run these commands from the repository root. Initialization downloads the provider.

```sh
terraform fmt -check
terraform init -backend=false
terraform validate
```

## Review a plan

Use a dedicated AWS sandbox with credentials configured outside the repository. Verify that the AMI is still available in the configured region and check the default VPC and subnet assumptions. Run `terraform plan` and inspect the proposed resource, region and outputs.

Applying a plan can incur AWS charges. Keep credentials, plan files and state out of Git. If you provision a lab instance, review a destroy plan and remove only resources belonging to your lab when finished.

[Christal Selvin · DevOps portfolio](https://github.com/christalselvin)
