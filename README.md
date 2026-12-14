# 🏗️ Infrastructure as Code & GitOps Environment

[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)]()
[![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)]()
[![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat&logo=proxmox&logoColor=white)]()
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)]()
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=github-actions&logoColor=white)]()
[![Status](https://img.shields.io/badge/Status-Active-success.svg)]()

This repository houses the end-to-end architecture, automated provisioning, and configuration management for a self-hosted private cloud infrastructure (*Homelab*).

The project serves as both a **Proof of Concept (PoC)** and a personal production environment demonstrating modern **DevOps, Site Reliability Engineering (SRE), and GitOps** practices.

## 🎯 Project Objectives & Implemented Practices

- **Declarative Provisioning (IaC):** Creating immutable, reproducible infrastructure using Terraform.
- **Idempotent Configuration Management:** Standardizing nodes and automating software deployment via Ansible.
- **Modular Architecture:** Leveraging Terraform modules and Ansible *Roles* to maximize code reusability.
- **Continuous Integration & Deployment (CI/CD):** Automated GitHub Actions pipelines powered by *Self-Hosted Runners* to operate securely behind the firewall.
- **Service Isolation:** Segmenting workloads across LXC containers (OS layer) and Docker (application layer).

---

## 📐 System Architecture & GitOps Workflow

The infrastructure lifecycle is fully automated and version-controlled within this repository. Any change pushed to the main branch triggers the reconciliation pipeline.

```text
 ┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐
 │ 1. Git (Source)  │      │ 2. CI/CD Pipeline│      │ 3. Hypervisor    │
 │ Code changes     ├─────►│ GitHub Actions   ├─────►│ Proxmox VE API   │
 │ (Push)           │      │ (Self-Hosted)    │      │                  │
 └──────────────────┘      └────────┬─────────┘      └─────────┬────────┘
                                    │                          │
                                    ▼                          ▼
 ┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐
 │ 6. Application   │      │ 5. Configuration │      │ 4. IaC / Compute │
 │ Docker / Compose │◄─────┤ Ansible Roles    │◄─────┤ Terraform State  │
 │ (Services UP)    │      │ (Idempotency)    │      │ (LXC Containers) │
 └──────────────────┘      └──────────────────┘      └──────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Virtualization / Compute** | Proxmox VE | Bare-metal hypervisor and LXC container management. |
| **Infrastructure (IaC)** | Terraform | Infrastructure state definition and automated provisioning. |
| **Configuration (CaC)** | Ansible | Orchestration, OS hardening, and dependency deployment. |
| **Containerization** | Docker & Compose | Microservice-level application isolation. |
| **CI/CD** | GitHub Actions | Workflow automation (*Pipelines*). |

---

## 📁 Repository Structure

The codebase is structured following separation-of-concerns best practices:

```text
├── .github/workflows/       # CI/CD pipeline definitions
├── ansible/                 # Playbooks and Roles (Configuration as Code)
│   ├── inventory.ini        # Dynamic/static node inventory
│   ├── site.yml             # Primary playbook orchestrator
│   └── roles/               
│       ├── common/          # Baseline tasks (hardening, utilities, users)
│       ├── docker/          # Automated Docker daemon installation
│       ├── media/           # Application stack (Workload A)
│       ├── proxy/           # Networking layer and Reverse Proxy (Workload B)
│       └── runner/          # CI/CD agent provisioning
├── compose/                 # Declarative Docker Compose manifests
│   ├── media/               
│   └── proxy/               
└── terraform/               # Infrastructure code (HCL)
    ├── modules/proxmox_lxc/ # Custom DRY module for standardizing LXC containers
    ├── lxc_*.tf             # Node-specific definitions
    ├── providers.tf         # Telmate/bpg provider configuration
    └── variables.tf         # Environment variable injection and state configuration
```

---

## 🤖 CI/CD Pipeline (GitHub Actions)

Deployment is fully automated. Upon a *push* or *merge* into the `main` branch, `main.yml` orchestrates the following workflow using an internal **Self-Hosted Runner**:
 
1. **Linting & Validation:** Syntax checks for Terraform and Ansible.
2. **Terraform Apply:** Synchronizes infrastructure state on Proxmox.
3. **Ansible Provisioning:** Runs the main playbook to apply configurations across LXC containers and redeploy affected Docker workloads.

### Required Secrets
For the pipeline to run properly, configure the following secrets in your GitHub repository settings (`Settings > Secrets and variables`):
- `PROXMOX_API_URL`
- `PROXMOX_API_TOKEN_ID`
- `PROXMOX_API_TOKEN_SECRET`
- `PROXMOX_PASSWORD`
- `SSH_PRIVATE_KEY` *(For Ansible SSH connections to LXC containers)*
- `SSH_PUBLIC_KEY`
- `ADMIN_IP`

---

## 🔒 Security & Secrets Management

To align with enterprise security standards, the project enforces:

1. **Secrets Injection:** Zero hardcoded credentials or tokens in the codebase. Terraform and Ansible consume secrets from CI/CD environment variables or local `.env` files.
2. **Principle of Least Privilege:** Uses an ephemeral *Self-Hosted Runner* communicating locally with the Proxmox API, avoiding exposing management panels to the public internet.
3. **Network Segmentation:** Publicly exposed services (Reverse Proxy) run in containers logically isolated from internal workloads.

---

## 🚀 Manual Deployment / Local Onboarding

To replicate or develop against this environment locally without triggering the CI/CD pipeline:

### 1. Provisioning (Terraform)
```bash
cd terraform
terraform init
terraform plan -out=tfplan
terraform apply "tfplan"
```

### 2. Configuration & Orchestration (Ansible)
Once the infrastructure provider reports a successful state, apply the system configuration:
```bash
cd ansible
ansible-playbook -i inventory.ini site.yml
```
