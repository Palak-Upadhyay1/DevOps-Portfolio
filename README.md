# 🚀 Production-Grade Cloud & DevOps Portfolio

[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)](https://www.ansible.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://www.linux.org/)

Welcome to my central Cloud and DevOps portfolio repository. This repository showcases real-world, enterprise-ready infrastructure projects focusing on **Infrastructure as Code (IaC)**, **Zero-Bastion Configuration Management**, and **Database Disaster Recovery**.

---

## 🏗️ High-Level Architecture

```mermaid
flowchart TD
    subgraph AWS["☁️ AWS Cloud (Region: ap-south-1)"]
        subgraph VPC["🌐 VPC (10.0.0.0/16)"]
            subgraph PublicSubnet["Public Subnet"]
                NAT["Internet Gateway / NAT Gateway"]
            end
            subgraph PrivateSubnet["Private Subnet (Database Layer)"]
                EC2["🖥️ EC2 (Amazon Linux 2023)<br/><b>PostgreSQL 15 Server</b>"]
            end
        end
        S3["🪣 S3 Staging Bucket<br/>(ot-ms-dev-tfstate)"]
    end

    Dev["👨‍💻 Developer / CI/CD"] -->|"1. Provisions Infra via Terraform"| VPC
    Ansible["⚙️ Ansible Automation Engine"] -->|"2. Connects via AWS SSM (Zero Bastion)"| EC2
    Ansible -.->|"Stages Modules"| S3
    NAT -->|"Outbound Internet"| PrivateSubnet

    classDef awsBox fill:#f8f9fa,stroke:#232f3e,stroke-width:2px,color:#232f3e;
    classDef vpcBox fill:#e9ecef,stroke:#495057,stroke-width:2px,color:#212529;
    classDef pubBox fill:#e3f2fd,stroke:#1976d2,stroke-width:1px,color:#0d47a1;
    classDef privBox fill:#e8f5e9,stroke:#388e3c,stroke-width:1px,color:#1b5e20;
    classDef ec2Box fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20;
    classDef s3Box fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100;

    class AWS awsBox;
    class VPC vpcBox;
    class PublicSubnet pubBox;
    class PrivateSubnet privBox;
    class EC2 ec2Box;
    class S3 s3Box;
```
---


## 📌 Featured Flagship Projects

### 1. Enterprise AWS Infrastructure & Zero-Bastion PostgreSQL Automation
* **Tech Stack:** Terraform, Ansible, AWS Systems Manager (SSM), S3, Amazon Linux 2023, PostgreSQL 15.
* **Core Problem Solved:** Traditional Ansible management requires exposed SSH ports (22), public IPs, or jump/bastion hosts, introducing major security vulnerabilities.
* **Key Implementations:**
  - **Dynamic Inventory (`amazon.aws.aws_ec2`):** Automated instance discovery using AWS tags (`Environment=dev`, `Application=postgres`) in Mumbai region (`ap-south-1`).
  - **Zero-Bastion SSM Integration:** Orchestrated Ansible module execution over AWS Systems Manager (`aws_ssm`) with S3 bucket staging (`ot-ms-dev-tfstate`) for 100% private, agentless communication.
  - **Idempotent PostgreSQL Playbook:** Automated package installation via `dnf`, database cluster initialization (`initdb`), network listen configuration (`*`), and client host-based authentication (`pg_hba.conf`).
  - **Service Reliability:** Configured automated systemd service management and restart handlers with zero downtime.

---

### 2. ResiliDB: Unified Multi-Tier Database Disaster Recovery Platform
* **Tech Stack:** PostgreSQL, Bash, Docker, S3, IAM, CloudWatch.
* **Core Problem Solved:** Enterprise databases face single-point-of-failure risks without structured Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO).
* **Key Implementations:**
  - **Multi-Tier DR Models:** Architected Hot Standby (synchronous streaming replication), Warm Standby (WAL shipping), and Cold Standby (encrypted S3 snapshots).
  - **Automated Health Monitoring & Failover:** Lightweight daemon tracking heartbeat metrics with automated failover promotion logic.
  - **Point-in-Time Recovery (PITR):** Continuous WAL archiving enabling zero-data-loss rollback to any specific second.

---

### 3. Modular AWS VPC Skeleton & Network Infrastructure
* **Tech Stack:** Terraform, AWS VPC, Route Tables, NAT Gateways, Security Groups.
* **Key Implementations:**
  - Developed reusable Terraform modules adhering to clean code standards and strict isolation between public, private, and database subnets.
  - Configured remote state storage with S3 and state locking with DynamoDB to eliminate state drift and race conditions.
  - Automated elastic IP and NAT Gateway provisioning for private subnet outbound internet access.

---


## 👤 Author
**Palak Upadhyay**  
* Cloud & DevOps Engineer  
* **LinkedIn:** [linkedin.com/in/palak-upadhyay-devops](https://www.linkedin.com/in/palak-upadhyay-devops)  
* **GitHub:** https://github.com/Palak-devop/DevOps-Portfolio  
* **Email:** upalak20@gmail.com
