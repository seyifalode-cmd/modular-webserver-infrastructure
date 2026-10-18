# Modular Web Server Infrastructure

Oluwaseyi Michael Falode | Cloud & DevOps Engineering | Toronto, ON

A cleanly modularized Terraform project that provisions a production-ready Apache web server on AWS EC2, demonstrating infrastructure separation of concerns with dedicated VPC and compute modules.

---

## Project at a Glance

| | |
|---|---|
| **Tools Used** | Terraform, AWS EC2, AWS VPC, AWS SSM Parameter Store |
| **Platform** | Amazon Web Services (us-east-1) |
| **Languages** | HCL (Terraform), Bash (user data) |
| **What It Does** | Deploys a VPC with full networking stack and a bootstrapped Apache HTTP server on Amazon Linux 2023, with the public URL surfaced as a Terraform output |

---

## The Problem This Project Solves

Infrastructure code that puts all resources into a single flat file becomes difficult to read, test, and reuse as complexity grows. When the VPC configuration, compute configuration, and outputs are tangled together, a change to the security group rules requires understanding the full file context. Extracting and reusing the VPC module across projects requires copy-paste, and copy-paste leads to drift.

This project demonstrates the solution: a modular Terraform architecture where networking resources (VPC, subnets, routing, security groups) are fully encapsulated in `modules/vpc`, and compute resources (EC2 instance, key pair, AMI lookup) are encapsulated in `modules/compute`. The root module (`main.tf`) does nothing except declare provider requirements and wire the two modules together — passing the VPC module's outputs (subnet ID, security group ID) directly into the compute module's inputs. This means the VPC configuration can be changed, tested, or replaced without touching the compute layer, and the compute module can be reused with a different network by simply pointing it at different inputs.

For engineers reviewing this project: note the use of AWS SSM Parameter Store to fetch the latest Amazon Linux 2023 AMI ID dynamically (`al2023-ami-kernel-default-x86_64`), rather than hardcoding an AMI string that becomes stale. The user data script bootstraps Apache HTTPD at instance launch, and the public URL is immediately available from `terraform output` after apply — no manual console lookup required.

---

## Architecture

```
Local Machine
     |
     | terraform apply
     v
+---------------------------------------+
|  ROOT MODULE (main.tf)                |
|  - Provider: AWS us-east-1            |
|  - Wires vpc outputs -> compute inputs|
+----+---------------------------+-------+
     |                           |
     v                           v
+------------------+   +------------------------+
| modules/vpc      |   | modules/compute        |
|                  |   |                        |
| - VPC            |   | - SSM AMI lookup       |
|   10.0.0.0/16    |   |   (Amazon Linux 2023)  |
| - Public Subnet  |   | - SSH key pair         |
|   10.0.1.0/24    |   | - EC2 t3.micro         |
| - IGW            |   | - user_data:           |
| - Route Table    |   |   yum install httpd    |
| - Security Group |   |   service httpd start  |
|   TCP 22, 80     |   |                        |
+------------------+   +------------------------+
         |                        |
         |   subnet_id            |
         |   security_group_id    |
         +----------->------------+
                                  |
                                  v
                          EC2 Public IP
                                  |
                          outputs.tf:
                          Apache-Webserver-Public-URL
                          = "http://<public-ip>"
```

---

## Repository Structure

```
modular-webserver-infrastructure/
├── main.tf              # Root: provider config, module instantiation, inter-module wiring
├── variables.tf         # Root-level variables (AWS region, default: us-east-1)
├── outputs.tf           # Outputs: full HTTP URL of the Apache webserver
├── modules/
│   ├── vpc/
│   │   ├── main.tf      # VPC, IGW, public subnet, route table, security group (22, 80)
│   │   ├── variables.tf # Region variable
│   │   └── outputs.tf   # Exports: subnet ID, security group ID, subnet CIDR
│   └── compute/
│       ├── main.tf      # EC2 instance, key pair, SSM AMI lookup, Apache user data
│       ├── variables.tf # Region, SSH key paths, subnet, security group inputs
│       ├── outputs.tf   # Exports: instance ID, public IP
│       └── projectansible  # (placeholder for future Ansible integration)
└── .gitignore
```

---

## How It Works

The root module declares the AWS provider at `us-east-1` and instantiates the `vpc` module with no additional inputs — the VPC module is fully self-contained with sensible defaults. After the VPC module applies, its outputs (`public_subnets`, `public_sg`, `subnet_ips`) are passed directly into the `compute` module as input variables. Terraform resolves this dependency graph automatically, ensuring the VPC is always created before the compute resources.

The VPC module creates a `/16` address space (`10.0.0.0/16`), a public subnet (`10.0.1.0/24`) pinned to the first available availability zone using a data source, an internet gateway, and a route table that sends `0.0.0.0/0` traffic through the gateway. The security group restricts inbound access to SSH (port 22) and HTTP (port 80) only.

The compute module queries SSM Parameter Store for the current Amazon Linux 2023 AMI — using the `al2023-ami-kernel-default-x86_64` parameter path, which reflects the AL2023 generation rather than the older Amazon Linux 2 path. The EC2 `t3.micro` instance runs a user data script that installs and starts Apache HTTPD. The root `outputs.tf` formats the instance's public IP as a complete `http://` URL, so the result of `terraform output` can be opened directly in a browser.

---

## Walkthrough

**1. Initialize the working directory**
```bash
terraform init
```

**2. Preview all planned resources**
```bash
terraform plan
```

**3. Apply**
```bash
terraform apply
```

**4. Get the webserver URL**
```bash
terraform output Apache-Webserver-Public-URL
# http://54.xxx.xxx.xxx
```

**5. Verify Apache is serving**
```bash
curl $(terraform output -raw Apache-Webserver-Public-URL)
# Should return the default Apache test page HTML
```

**6. SSH into the instance if needed**
```bash
ssh -i ~/.ssh/id_ed25519 ec2-user@<public-ip>
```

**7. Destroy when done**
```bash
terraform destroy
```

---

## How to Reproduce

**Prerequisites**
- Terraform >= 0.15.5
- AWS credentials configured
- SSH key pair at `~/.ssh/id_ed25519` and `~/.ssh/id_ed25519.pub`

```bash
# Clone the repository
git clone https://github.com/<your-username>/modular-webserver-infrastructure.git
cd modular-webserver-infrastructure

# Update SSH key paths if they differ from defaults:
# Edit modules/compute/variables.tf
# ssh_key_public  = "~/.ssh/your-key.pub"
# ssh_key_private = "~/.ssh/your-key"

# Deploy
terraform init
terraform apply -auto-approve

# Access the webserver
open $(terraform output -raw Apache-Webserver-Public-URL)

# Clean up
terraform destroy -auto-approve
```

---

*Oluwaseyi Michael Falode · Cybersecurity & Cloud Security Engineer · Toronto, ON*
