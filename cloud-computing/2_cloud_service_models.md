# Cloud Service Models

There are three main cloud models. They differ in what the user manages vs. what the provider manages.

---

## 1. On-Premises (Self-managed IT)
Managed by user:
- Data & Access
- Application
- Runtime
- Operating System
- Virtual Machine
- Compute (CPU)
- Networking
- Storage

Example: Traditional in-house data centers.

---

## 2. IaaS (Infrastructure as a Service)
Provider manages hardware; you manage the rest.

You manage:
- Data & Access
- Application
- Runtime
- Operating System

Provider manages:
- VM, Compute, Networking, Storage

Examples: AWS EC2, Azure VM, Google Compute Engine.

---

## 3. PaaS (Platform as a Service)
Provider manages infrastructure and runtime so you focus on development.

You manage:
- Data & Application

Provider manages:
- Runtime, OS, VM, Compute, Network, Storage

Examples: Heroku, AWS Elastic Beanstalk, Google App Engine.

---

## 4. SaaS (Software as a Service)
The provider manages everything.

You simply use the software via the internet.

Examples: Gmail, Office 365, Dropbox.

---

### Summary
| Model | User Manages | Provider Manages | Example |
|-------|---------------|------------------|----------|
| On-Premises | Everything | Nothing | Company-owned servers |
| IaaS | OS, app, data | Hardware infra | AWS EC2 |
| PaaS | App & Data | Infra + runtime | Heroku |
| SaaS | Nothing | Everything | Gmail |
