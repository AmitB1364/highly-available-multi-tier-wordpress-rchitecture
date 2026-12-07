# Highly Available Multi-Tier WordPress Architecture on AWS (CloudFormation)
Multi-tier VPC across 2 Availability Zones with Public, App, and Database subnets, IGW, redundant NAT Gateways, ALB and CDN.

![IaaC]AWS-CloudFormation 
![Architecture] Architecture-Multi--AZ
![OS]Amazon Linux-2023 

A production-ready, self-healing **3-Tier WordPress infrastructure** deployed via **AWS CloudFormation** across two Availability Zones in `us-east-1`. Designed around the **AWS Well-Architected Framework**, this project eliminates hardcoded credentials, enforces strict network isolation, and automates horizontal scaling with shared persistent storage.

---

## Architecture Overview

![Architecture Diagram](docs/architecture.png)

### Key Architectural Highlights
* **Multi-AZ Network Isolation (`10.0.0.0/16`):** Segregated across 6 subnets (2 Public, 2 Private Application, 2 Private Database) spanning 2 Availability Zones, with redundant NAT Gateways for AZ-independent outbound access.
* **Chained Security Groups:** Zero public ingress to compute, storage, or database tiers—each layer accepts traffic strictly from the upstream Security Group ID (`CloudFront Prefix List -> ALB SG -> App SG -> EFS/RDS SG`).
* **Zero-Hardcoded-Secrets Posture:** RDS MySQL credentials are generated dynamically in **AWS Secrets Manager** and injected into PHP-FPM memory at boot via least-privilege **IAM Instance Profiles** (`secretsmanager:GetSecretValue`).
* **Elastic Auto Scaling & Shared Storage:** An Auto Scaling Group (`2–4` EC2 instances running Amazon Linux 2023, Apache, and PHP-FPM) mounts an encrypted **Amazon EFS** file system at `/var/www/html` for real-time media and plugin consistency.
* **End-to-End TLS & Edge Acceleration:** Public **ACM** SSL/TLS termination on the Application Load Balancer paired with **Amazon CloudFront** edge caching (`/wp-content/*` and `/wp-includes/*`).

---

## Repository Structure

├── README.md
├── docs/
│   └── architecture.png             # Multi-tier AWS architecture diagram
├── infrastructure/
    └── wordpress-stack.yaml     # Complete CloudFormation Infrastructure-as-Code

