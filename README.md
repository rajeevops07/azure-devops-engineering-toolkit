# Azure DevOps Engineering Toolkit

[![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-YAML_Templates-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white)](https://azure.microsoft.com/en-us/products/devops)
[![PowerShell](https://img.shields.io/badge/PowerShell-Automation-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](https://learn.microsoft.com/powershell/)

Reusable **Azure DevOps YAML pipeline templates** for **Terraform, Docker, and Kubernetes**, **PowerShell** automation scripts, **Workload Identity Federation** guidance, environment protection/approval templates, and automated rollback scripts.

## Pipeline Architecture

```mermaid
flowchart LR
    TPL["Reusable YAML Templates"] --> CI["Build (Terraform / Docker / K8s)"]
    CI --> GATE["Approval & Environment Protection"]
    GATE --> CD["Deploy (Workload Identity Federation)"]
    CD -->|On Failure| RB["Automated Rollback"]
```
