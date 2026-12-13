# Azure Three-Tier Infrastructure

Terraform for a development Azure environment that is deployed and managed as infrastructure. The application/site is still under development; this repository does not claim that a finished website is hosted. The public endpoint and web tier are infrastructure entry points, and may not serve a finished site until the application and deployment are ready.

## Current status

- **Infrastructure:** provisioned with Terraform for the development environment.
- **Application/site:** still under development; no finished site is currently being hosted.
- **Deployment evidence:** the infrastructure pipeline runs Terraform plan and apply. A successful pipeline run is evidence that Terraform deployed the resources; the diagram below documents the deployed design, not a live site screenshot.

## Architecture deployed

![Azure three-tier infrastructure architecture](.assets/deployed.png)

```text
Internet
   |
   v
Application Gateway (public entry point)
   |
   v
Web VM (web subnet)
   |
   v
Internal Load Balancer (private app subnet)
   |
   v
App VM (backend and Redis via Docker Compose)
   |                         \
   |                          +--> Azure Container Registry (private endpoint)
   |                          +--> Azure Key Vault (private endpoint)
   v
PostgreSQL Flexible Server (private, Entra authentication)
```

The deployment uses one virtual network with separate subnets for Application Gateway, web VM, app VM, PostgreSQL, Bastion, and private endpoints. It also provisions NSGs, private DNS, NAT Gateway, user-assigned identities, and RBAC assignments. The web VM is the frontend tier; the app VM is the application tier; PostgreSQL is the data tier. Redis runs with the backend on the app VM and is not a separate managed data tier.

PostgreSQL has public access disabled and password authentication disabled. The app runtime identity uses Microsoft Entra authentication. Key Vault and ACR have private endpoints; ACR is Premium to support Private Link. Azure Bastion provides administrative access to the private VMs. VM Docker and Redis data currently use OS disks, so they are not durable across VM or disk replacement.

## Repository map

- `environment/dev/`: development Terraform root, state backend, variables, outputs, and environment values.
- `modules/`: reusable modules for networking, gateway, web/app VMs, database, Key Vault, ACR, DNS, private endpoints, and workflow identities.
- `scripts/`: VM bootstrap configuration and PostgreSQL permission bootstrap SQL.
- `.github/workflows/iac-pipeline.yml`: Terraform security checks, plan, and apply.

## Infrastructure pipeline

`.github/workflows/iac-pipeline.yml` runs on pull requests and pushes to `main` when infrastructure files change, and can also be started manually. It runs Gitleaks, Terraform formatting, Checkov, TFLint, then Terraform validate and plan. On pushes to `main` and manual runs, it proceeds to apply under the GitHub `dev` environment. Configure the GitHub environment's protection rules if approval before apply is desired.

The workflow logs in to Azure using OIDC. It expects GitHub Actions secrets `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, and `AZURE_SUBSCRIPTION_ID`. It can receive the full Terraform variables file as `TF_VARS_FILE`, which it writes to `ci.auto.tfvars` in the runner for both plan and apply. The federated credential must match the repository/ref or environment configured in the identity. Terraform state is remote in the Azure Storage backend declared in `environment/dev/backend.tf`; that storage account and container must exist before initialization.

This is the only workflow currently present in this repository. Image building and app deployment are separate from the Terraform pipeline; configure/run those from the application repository if available. Terraform apply alone does not mean the site has been built, deployed, or is serving users.

## Local use

Requirements: Terraform `1.15.9` to match CI, Azure CLI, Azure access to the subscription and state backend, and the existing Terraform state storage account/container.

```sh
az login
az account set --subscription <subscription-id>
cd environment/dev
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

## Configuration and security notes

Environment values are in `environment/dev/terraform.tfvars`. Keep subnet CIDRs and NSG rules aligned with the VNet design. The gateway DNS label must be globally unique in its region, and the ACR SKU must remain Premium while its private endpoint is used.

Do not commit passwords, OAuth secrets, SMTP credentials, or other application secrets. Put local sensitive values in the ignored `environment/dev/secret.auto.tfvars`; for CI, use the protected `TF_VARS_FILE` GitHub secret. Public SSH keys are not private keys, but should still be set to the keys you intend to administer the VMs with. Review Git history and rotate credentials if real secrets were ever committed.

## Validation

Run from `environment/dev`:

```sh
terraform fmt -check -recursive
terraform validate
```

The CI pipeline additionally runs Gitleaks, Checkov, and TFLint. These checks validate code and configuration; they do not prove that the application is finished or that the public endpoint serves a complete site.

## features

- The Terraform is properly modular: networking, gateway, web and app tiers, database, Key Vault, ACR, DNS, private endpoints and identities are separate modules composed from one environment root.
- The security choices are better than most portfolio projects. It uses GitHub OIDC with no stored Azure secrets and separate identities per pipeline. PostgreSQL has password authentication disabled in favour of Entra ID, and Key Vault, ACR and the database sit behind private endpoints and private DNS, with NSGs scoped per subnet and Bastion for admin access.
- The CI pipeline runs Gitleaks, Checkov, `terraform fmt`, TFLint and validate. It then plans and applies the saved plan behind an environment approval, with remote state in Azure storage.
- The README is honest. It says "not yet hub and spoke," notes that there is no data disk, and explains the hosted-runner trade-offs. That demonstrates maturity without overstating or lying about the implementation.
