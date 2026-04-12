R# Building a Production-Grade Terraform Module Library on Azure with HashiCorp Vault and Terraform Cloud

**Author:** Dylan Bryson  
**Role:** Cloud Engineer  
**Stack:** Azure · Terraform · HashiCorp Vault · GitHub Actions · Terraform Cloud  
**Completed:** April 2026

---

## Table of Contents

1. [Overview](#overview)
2. [The Problem Being Solved](#the-problem-being-solved)
3. [Architecture](#architecture)
4. [Prerequisites](#prerequisites)
5. [Part 1 — Repository Setup](#part-1--repository-setup)
6. [Part 2 — Terraform Cloud Setup](#part-2--terraform-cloud-setup)
7. [Part 3 — HashiCorp Vault Configuration](#part-3--hashicorp-vault-configuration)
   - [vault-infra/variables.tf](#vault-infravariablestf)
   - [vault-infra/main.tf](#vault-inframaintf)
   - [Deploying Vault Config](#deploying-vault-config)
8. [Part 4 — Terraform Modules](#part-4--terraform-modules)
   - [VNet Module](#vnet-module)
   - [ACR Module](#acr-module)
   - [AKS Module](#aks-module)
9. [Part 5 — GitHub Actions Pipelines](#part-5--github-actions-pipelines)
   - [validate.yml](#validateyml)
   - [publish.yml](#publishyml)
   - [security.yml](#securityyml)
10. [Part 6 — Example Configuration](#part-6--example-configuration)
11. [Part 7 — Security Hardening](#part-7--security-hardening)
12. [Complete Repository Structure](#complete-repository-structure)
13. [Lessons Learned](#lessons-learned)
14. [Interview Talking Points](#interview-talking-points)

---

## Overview

This document walks through the end-to-end build of a private Terraform module library published to a Terraform Cloud registry, secured with HashiCorp Vault dynamic credential issuance via GitHub OIDC. The goal was to solve a real organizational problem — infrastructure drift caused by teams writing their own Terraform from scratch — and replace it with a centralized, opinionated, and versioned module library that any team can consume with a few lines of HCL.

The security architecture is intentionally zero-trust: no Azure credentials are stored anywhere in GitHub. Instead, the pipeline authenticates to Vault using a short-lived OIDC token scoped to the specific repository, and Vault issues a dynamic Azure service principal that expires when the pipeline job ends.

---

## The Problem Being Solved

When teams write their own Terraform independently, you end up with:

- VNets with inconsistent address spaces across environments
- AKS clusters with different node pool configurations and no standard security baseline
- ACR instances with admin users enabled, no geo-replication policy, inconsistent SKU tiers
- AzureRM provider versions that differ by two or three major versions between teams
- Security drift that only surfaces during audits or incidents

A module library fixes this. Instead of a team writing 200 lines of Terraform to deploy an AKS cluster, they call a versioned module with five variables and receive a cluster that meets every security and naming standard the organization has defined. The module owner controls the defaults, validates the inputs, and handles provider upgrades centrally.

---

## Architecture

```
GitHub Repository: terraform-azure-modules
├── modules/
│   ├── vnet/          ← Azure Virtual Network module
│   ├── acr/           ← Azure Container Registry module
│   └── aks/           ← Azure Kubernetes Service module
├── examples/
│   └── complete/      ← Reference implementation calling all three modules
├── vault-infra/       ← Terraform config managing Vault itself
└── .github/workflows/
    ├── validate.yml   ← Runs on every pull request
    ├── publish.yml    ← Publishes to Terraform Cloud on version tag
    └── security.yml   ← tfsec security scanning

Terraform Cloud
└── Private Module Registry
    └── azure/terraform-azure-modules (v1.1.3)

HashiCorp Vault
├── JWT Auth Method       ← Validates GitHub Actions OIDC tokens
└── Azure Secrets Engine  ← Issues dynamic Azure SP credentials
```

### How the OIDC Flow Works

```
GitHub Actions Runner
        │
        │  1. Request OIDC token
        │     sub: repo:Dylanbeejames/terraform-azure-modules:*
        ▼
GitHub OIDC Provider (token.actions.githubusercontent.com)
        │
        │  2. Return signed JWT
        ▼
HashiCorp Vault (JWT Auth)
        │
        │  3. Verify signature against GitHub public keys
        │  4. Check sub claim matches bound_claims on role
        │  5. Return Vault token (scoped to azure/creds/*)
        ▼
Vault Azure Secrets Engine
        │
        │  6. Issue Azure SP credentials (TTL: 1h)
        │  7. Return client_id + client_secret
        ▼
GitHub Actions (ARM_CLIENT_ID / ARM_CLIENT_SECRET)
        │
        │  8. terraform validate + publish to Terraform Cloud
        ▼
Terraform Cloud Registry (v1.1.3 published)
```

---

## Prerequisites

| Requirement | Version Used | Notes |
|---|---|---|
| Azure Subscription | — | Free tier works |
| Azure CLI | 2.84.0 | `az --version` |
| Terraform | 1.14.8 | `terraform --version` |
| Vault | 1.21.4 | `vault --version` |
| GitHub Account | — | Public repo required for free TF Cloud |
| Terraform Cloud Account | — | Free tier at app.terraform.io |
| ngrok | 3.36.1 | Exposes local Vault to GitHub Actions runners |

---

## Part 1 — Repository Setup

### Create the Repository

Created a public repository named `terraform-azure-modules` on GitHub with a README file initialized.

### Clone and Create Folder Structure

```bash
git clone https://github.com/Dylanbeejames/terraform-azure-modules.git
cd terraform-azure-modules

# Windows Command Prompt
mkdir modules\vnet modules\acr modules\aks
mkdir examples\complete
mkdir .github\workflows
mkdir vault-infra
```

### Configure Git Identity

```bash
git config --global user.email "dylanbryson432@gmail.com"
git config --global user.name "Dylan"
```

### Add .gitignore

Created before any commit containing secrets:

```
vault-infra/terraform.tfvars
vault-infra/.terraform/
vault-infra/terraform.tfstate
vault-infra/terraform.tfstate.backup
```

### Initial Commit

```bash
git add .
git commit -m "feat(repo): initial folder structure"
git push
```

---

## Part 2 — Terraform Cloud Setup

### Create Organization

Signed in at `https://app.terraform.io` and created organization: `dylan-terraform`.

### Generate API Token

Navigated to **User Settings → Tokens → Create an API token**, named it `github-actions`.

### Add GitHub Secrets

| Secret Name | Value |
|---|---|
| `TF_API_TOKEN` | Terraform Cloud API token |
| `VAULT_ADDR` | ngrok public URL (e.g. `https://riddance-gory-spookily.ngrok-free.dev`) |

### Connect GitHub VCS

Registered a GitHub OAuth App at `github.com/settings/applications/new`:

| Field | Value |
|---|---|
| Application name | `HCP Terraform (dylan-terraform)` |
| Homepage URL | `https://app.terraform.io` |
| Authorization callback URL | `https://app.terraform.io/auth/<id>/callback` |

Pasted the Client ID and generated Client Secret into Terraform Cloud's VCS provider setup under **Organization Settings → VCS Providers**.

---

## Part 3 — HashiCorp Vault Configuration

### Why Vault Instead of GitHub Secrets

| Approach | Credential Lifetime | Stored Where | Audit Trail |
|---|---|---|---|
| GitHub Secrets | Indefinite | GitHub (any repo admin can read) | No |
| Vault Dynamic Secrets | 1 hour (auto-revoked) | Nowhere — issued at runtime | Yes, per pipeline run |

### Start Vault in Dev Mode

```bash
# Terminal 1 — keep this running throughout the lab
vault server -dev
```

Copy the Root Token and Unseal Key from output. Then expose Vault publicly:

```bash
# Terminal 2
ngrok http 8200
# Copy the forwarding URL: https://riddance-gory-spookily.ngrok-free.dev
```

### vault-infra/variables.tf

```hcl
variable "vault_address" {
  description = "Vault server URL."
  type        = string
}

variable "github_org" {
  description = "Your GitHub organization or username."
  type        = string
}

variable "github_repo" {
  description = "Repository name for the terraform-azure-modules repo."
  type        = string
  default     = "terraform-azure-modules"
}

variable "azure_subscription_id" {
  type      = string
  sensitive = true
}

variable "azure_tenant_id" {
  type      = string
  sensitive = true
}

variable "vault_sp_client_id" {
  description = "Client ID of the SP Vault uses to create dynamic credentials."
  type        = string
  sensitive   = true
}

variable "vault_sp_client_secret" {
  description = "Client secret of the SP Vault uses to create dynamic credentials."
  type        = string
  sensitive   = true
}
```

### vault-infra/main.tf

```hcl
terraform {
  required_providers {
    vault = {
      source  = "hashicorp/vault"
      version = "~> 3.0"
    }
  }
}

provider "vault" {
  address = var.vault_address
  # Vault token is read from the VAULT_TOKEN environment variable
}

# JWT Auth Method
# Enables Vault to accept GitHub Actions OIDC tokens.
# Vault fetches GitHub's public keys from the discovery URL to verify signatures.
resource "vault_jwt_auth_backend" "github_actions" {
  path               = "jwt"
  type               = "jwt"
  bound_issuer       = "https://token.actions.githubusercontent.com"
  oidc_discovery_url = "https://token.actions.githubusercontent.com"
  description        = "GitHub Actions OIDC authentication"
}

# Vault Policy
# Least-privilege: scoped only to reading Azure credentials.
resource "vault_policy" "github_actions_azure" {
  name = "github-actions-azure"

  policy = <<-EOT
    path "azure/creds/github-actions-role" {
      capabilities = ["read"]
    }
  EOT
}

# JWT Role
# Binds the policy to a specific GitHub repository.
# Any token from a different repository will be rejected.
resource "vault_jwt_auth_backend_role" "github_actions_azure" {
  backend        = vault_jwt_auth_backend.github_actions.path
  role_name      = "github-actions-azure"
  role_type      = "jwt"
  token_policies = [vault_policy.github_actions_azure.name]
  token_ttl      = 3600

  bound_audiences = ["https://vault.hashicorp.com"]
  bound_claims = {
    sub = "repo:${var.github_org}/${var.github_repo}:ref:refs/heads/main"
  }
  user_claim = "sub"
}

# Azure Secrets Engine
# Issues dynamic Azure service principal credentials.
resource "vault_azure_secret_backend" "azure" {
  path            = "azure"
  subscription_id = var.azure_subscription_id
  tenant_id       = var.azure_tenant_id
  client_id       = var.vault_sp_client_id
  client_secret   = var.vault_sp_client_secret
  description     = "Dynamic Azure credentials for GitHub Actions"
}

# Azure Role
# Contributor on the subscription, 1-hour TTL.
resource "vault_azure_secret_backend_role" "github_actions" {
  backend = vault_azure_secret_backend.azure.path
  role    = "github-actions-role"
  ttl     = "1h"
  max_ttl = "2h"

  azure_roles {
    role_name = "Contributor"
    scope     = "/subscriptions/${var.azure_subscription_id}"
  }
}
```

### Deploying Vault Config

```bash
cd vault-infra

# Windows Command Prompt
set VAULT_TOKEN=<root-token>
set VAULT_ADDR=https://<ngrok-url>

terraform init
terraform plan
terraform apply
```

### Create Vault Service Principal in Azure

```bash
az ad sp create-for-rbac \
  --name "vault-sp" \
  --role "Owner" \
  --scopes "/subscriptions/<subscription-id>"
```

Required Azure AD permissions:
- Application Administrator role in Microsoft Entra ID
- `Application.ReadWrite.All` Microsoft Graph API permission with admin consent

### Fix JWT Role for Tag-Based Pushes

The publish pipeline triggers on tags, so the `sub` claim contains `refs/tags/v*` not `refs/heads/main`. A glob pattern accepts both:

```json
{
  "role_type": "jwt",
  "user_claim": "sub",
  "bound_audiences": ["https://vault.hashicorp.com"],
  "bound_claims_type": "glob",
  "bound_claims": {
    "sub": "repo:Dylanbeejames/terraform-azure-modules:*"
  },
  "token_policies": ["github-actions-azure"],
  "token_ttl": 3600
}
```

```bash
vault write auth/jwt/role/github-actions-azure @C:\vault\role.json
```

---

## Part 4 — Terraform Modules

### Design Principles

- Security-conscious defaults baked in (ACR admin disabled, AKS managed identity, Azure CNI)
- Consistent `variables.tf` / `main.tf` / `outputs.tf` structure across all modules
- Outputs designed to chain modules together (`subnet_ids` map → AKS `subnet_id`)
- Input validation where it adds value (ACR SKU)

---

### VNet Module

#### modules/vnet/variables.tf

```hcl
variable "name" {
  description = "Name of the virtual network."
  type        = string
}

variable "resource_group_name" {
  description = "Name of the resource group to deploy into."
  type        = string
}

variable "location" {
  description = "Azure region."
  type        = string
}

variable "address_space" {
  description = "Address space for the VNet. List of CIDR blocks."
  type        = list(string)
  default     = ["10.0.0.0/16"]
}

variable "subnets" {
  description = "Map of subnets to create. Key is subnet name, value is CIDR."
  type        = map(string)
  default     = {}
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

#### modules/vnet/main.tf

```hcl
resource "azurerm_virtual_network" "this" {
  name                = var.name
  resource_group_name = var.resource_group_name
  location            = var.location
  address_space       = var.address_space
  tags                = var.tags
}

resource "azurerm_subnet" "this" {
  for_each = var.subnets

  name                 = each.key
  resource_group_name  = var.resource_group_name
  virtual_network_name = azurerm_virtual_network.this.name
  address_prefixes     = [each.value]
}
```

#### modules/vnet/outputs.tf

```hcl
output "vnet_id" {
  value = azurerm_virtual_network.this.id
}

output "vnet_name" {
  value = azurerm_virtual_network.this.name
}

output "subnet_ids" {
  value = { for k, v in azurerm_subnet.this : k => v.id }
}
```

---

### ACR Module

#### modules/acr/variables.tf

```hcl
variable "name" {
  description = "Name of the container registry. Must be globally unique, alphanumeric only."
  type        = string
}

variable "resource_group_name" {
  type = string
}

variable "location" {
  type = string
}

variable "sku" {
  description = "SKU tier. Basic for labs, Standard for production, Premium for geo-replication."
  type        = string
  default     = "Standard"
  validation {
    condition     = contains(["Basic", "Standard", "Premium"], var.sku)
    error_message = "SKU must be Basic, Standard, or Premium."
  }
}

variable "admin_enabled" {
  description = "Enable admin user. Disabled by default — use Managed Identity instead."
  type        = bool
  default     = false
}

variable "georeplications" {
  description = "List of regions to geo-replicate to. Requires Premium SKU."
  type        = list(string)
  default     = []
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

#### modules/acr/main.tf

```hcl
resource "azurerm_container_registry" "this" {
  name                = var.name
  resource_group_name = var.resource_group_name
  location            = var.location
  sku                 = var.sku
  admin_enabled       = var.admin_enabled
  tags                = var.tags

  dynamic "georeplications" {
    for_each = var.sku == "Premium" ? var.georeplications : []
    content {
      location = georeplications.value
    }
  }
}
```

#### modules/acr/outputs.tf

```hcl
output "acr_id" {
  value = azurerm_container_registry.this.id
}

output "acr_name" {
  value = azurerm_container_registry.this.name
}

output "login_server" {
  value = azurerm_container_registry.this.login_server
}
```

---

### AKS Module

> **Note:** Targets AzureRM provider v4.x. Key changes from v3: `enable_auto_scaling` renamed to `auto_scaling_enabled`, `managed` argument removed from AAD RBAC block, `tenant_id` now required.

#### modules/aks/variables.tf

```hcl
variable "name" {
  description = "Name of the AKS cluster."
  type        = string
}

variable "resource_group_name" {
  type = string
}

variable "location" {
  type = string
}

variable "kubernetes_version" {
  description = "Kubernetes version. Pin to a specific version for production stability."
  type        = string
  default     = "1.29"
}

variable "node_count" {
  description = "Initial number of nodes in the default node pool."
  type        = number
  default     = 2
}

variable "node_vm_size" {
  description = "VM size for default node pool."
  type        = string
  default     = "Standard_D2s_v3"
}

variable "subnet_id" {
  description = "Subnet ID for the node pool."
  type        = string
}

variable "acr_id" {
  description = "ACR resource ID to grant AcrPull access to the cluster identity."
  type        = string
  default     = null
}

variable "enable_auto_scaling" {
  type    = bool
  default = true
}

variable "min_count" {
  type    = number
  default = 1
}

variable "max_count" {
  type    = number
  default = 5
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

#### modules/aks/main.tf

```hcl
resource "azurerm_kubernetes_cluster" "this" {
  name                = var.name
  location            = var.location
  resource_group_name = var.resource_group_name
  dns_prefix          = var.name
  kubernetes_version  = var.kubernetes_version
  tags                = var.tags

  default_node_pool {
    name                 = "default"
    vm_size              = var.node_vm_size
    vnet_subnet_id       = var.subnet_id
    auto_scaling_enabled = var.enable_auto_scaling
    node_count           = var.enable_auto_scaling ? null : var.node_count
    min_count            = var.enable_auto_scaling ? var.min_count : null
    max_count            = var.enable_auto_scaling ? var.max_count : null
  }

  identity {
    type = "SystemAssigned"
  }

  network_profile {
    network_plugin = "azure"
    network_policy = "azure"
  }

  azure_active_directory_role_based_access_control {
    azure_rbac_enabled = true
    tenant_id          = "fe994436-e72d-4f10-8bf0-1b946f3f2386"
  }

  lifecycle {
    ignore_changes = [
      default_node_pool[0].node_count,
      kubernetes_version,
    ]
  }
}

resource "azurerm_role_assignment" "acr_pull" {
  count = var.acr_id != null ? 1 : 0

  principal_id         = azurerm_kubernetes_cluster.this.kubelet_identity[0].object_id
  role_definition_name = "AcrPull"
  scope                = var.acr_id
}
```

#### modules/aks/outputs.tf

```hcl
output "cluster_id" {
  value = azurerm_kubernetes_cluster.this.id
}

output "cluster_name" {
  value = azurerm_kubernetes_cluster.this.name
}

output "kube_config" {
  value     = azurerm_kubernetes_cluster.this.kube_config_raw
  sensitive = true
}

output "kubelet_identity_object_id" {
  value = azurerm_kubernetes_cluster.this.kubelet_identity[0].object_id
}
```

---

## Part 5 — GitHub Actions Pipelines

### validate.yml

```yaml
name: Validate Modules

on:
  pull_request:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        module: [vnet, acr, aks]

    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.7.0"
          cli_config_credentials_token: ${{ secrets.TF_API_TOKEN }}

      - name: Terraform Format Check — ${{ matrix.module }}
        working-directory: modules/${{ matrix.module }}
        run: terraform fmt -check -recursive

      - name: Terraform Init — ${{ matrix.module }}
        working-directory: modules/${{ matrix.module }}
        run: terraform init

      - name: Terraform Validate — ${{ matrix.module }}
        working-directory: modules/${{ matrix.module }}
        run: terraform validate
```

### publish.yml

```yaml
name: Publish Module Version

on:
  push:
    tags:
      - 'v*.*.*'

permissions:
  id-token: write
  contents: read

jobs:
  publish:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Get Vault Token via OIDC
        id: vault-auth
        uses: hashicorp/vault-action@v2
        with:
          url: ${{ secrets.VAULT_ADDR }}
          namespace: ${{ secrets.VAULT_NAMESPACE }}
          method: jwt
          role: github-actions-azure
          exportToken: true
          jwtGithubAudience: https://vault.hashicorp.com

      - name: Wait for Vault token
        run: sleep 10

      - name: Get Dynamic Azure Credentials from Vault
        id: azure-creds
        uses: hashicorp/vault-action@v2
        with:
          url: ${{ secrets.VAULT_ADDR }}
          namespace: ${{ secrets.VAULT_NAMESPACE }}
          token: ${{ env.VAULT_TOKEN }}
          secrets: |
            azure/creds/github-actions-role client_id | AZURE_CLIENT_ID ;
            azure/creds/github-actions-role client_secret | AZURE_CLIENT_SECRET

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.7.0"
          cli_config_credentials_token: ${{ secrets.TF_API_TOKEN }}

      - name: Validate all modules
        run: |
          for module in modules/*/; do
            echo "Validating $module..."
            cd $module
            terraform init -backend=false
            terraform validate
            cd -
          done
        env:
          ARM_CLIENT_ID: ${{ env.AZURE_CLIENT_ID }}
          ARM_CLIENT_SECRET: ${{ env.AZURE_CLIENT_SECRET }}
          ARM_SUBSCRIPTION_ID: 4d568ae7-440f-4b6e-a94d-6bd2179c3a76
          ARM_TENANT_ID: fe994436-e72d-4f10-8bf0-1b946f3f2386

      - name: Publish module version to Terraform Cloud
        run: |
          TAG=${GITHUB_REF#refs/tags/}
          MODULE_NAME=$(echo $GITHUB_REPOSITORY | cut -d'/' -f2)
          curl -s \
            --header "Authorization: Bearer ${{ secrets.TF_API_TOKEN }}" \
            --header "Content-Type: application/vnd.api+json" \
            --data "{\"data\":{\"type\":\"registry-module-versions\",\"attributes\":{\"version\":\"${TAG#v}\"}}}" \
            https://app.terraform.io/api/v2/organizations/dylan-terraform/registry-modules/private/dylan-terraform/${MODULE_NAME}/versions
          echo "Published version ${TAG} to Terraform Cloud"
```

### security.yml

```yaml
name: Security Scan

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  tfsec:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Run tfsec
        uses: aquasecurity/tfsec-action@v1.0.0
        with:
          working_directory: .
          soft_fail: true
          format: lovely
          additional_args: --minimum-severity MEDIUM
```

---

## Part 6 — Example Configuration

### examples/complete/main.tf

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
  cloud {
    organization = "dylan-terraform"
    workspaces {
      name = "azure-modules-example"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "example" {
  name     = "rg-modules-example"
  location = "East US"
}

module "vnet" {
  source  = "app.terraform.io/dylan-terraform/terraform-azure-modules/azure"
  version = "~> 1.0"

  name                = "vnet-example"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  address_space       = ["10.0.0.0/16"]

  subnets = {
    "snet-aks"  = "10.0.1.0/24"
    "snet-misc" = "10.0.2.0/24"
  }
}

module "acr" {
  source  = "app.terraform.io/dylan-terraform/terraform-azure-modules/azure"
  version = "~> 1.0"

  name                = "acrexamplemodule"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  sku                 = "Standard"
}

module "aks" {
  source  = "app.terraform.io/dylan-terraform/terraform-azure-modules/azure"
  version = "~> 1.0"

  name                = "aks-example"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  subnet_id           = module.vnet.subnet_ids["snet-aks"]
  acr_id              = module.acr.acr_id
  enable_auto_scaling = true
  min_count           = 1
  max_count           = 3
}
```

---

## Part 7 — Security Hardening

### Branch Protection

A branch ruleset named `protect-main` was applied via **Settings → Branches → Add branch ruleset**:

| Rule | Purpose |
|---|---|
| Restrict deletions | Prevents accidental branch deletion |
| Require pull request before merging | All changes must go through a reviewed PR |
| Require status checks to pass (`validate`) | Modules must validate before merge |
| Block force pushes | Prevents history rewriting on main |

### Conventional Commits

All commit messages follow the format `type(scope): description`:

| Type | When to Use |
|---|---|
| `feat` | New feature or module |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `ci` | CI/CD pipeline changes |
| `chore` | Maintenance, deps, cleanup |
| `refactor` | Code restructure, no behavior change |

### PR Template

Located at `.github/PULL_REQUEST_TEMPLATE/pull_request_template.md` — automatically populates every new PR with a checklist enforcing conventional commits, formatting checks, and documentation requirements.

### tfsec Scan Results

Initial scan returned zero findings across all modules:

```
critical    0
high        0
medium      0
low         0

No problems detected!
```

---

## Complete Repository Structure

```
terraform-azure-modules/
├── .github/
│   ├── PULL_REQUEST_TEMPLATE/
│   │   └── pull_request_template.md
│   └── workflows/
│       ├── validate.yml       ← PR validation (matrix: vnet, acr, aks)
│       ├── publish.yml        ← Tag-based publishing to Terraform Cloud
│       └── security.yml       ← tfsec security scanning
├── examples/
│   └── complete/
│       └── main.tf            ← Reference implementation
├── modules/
│   ├── acr/
│   │   ├── main.tf
│   │   ├── outputs.tf
│   │   └── variables.tf
│   ├── aks/
│   │   ├── main.tf
│   │   ├── outputs.tf
│   │   └── variables.tf
│   └── vnet/
│       ├── main.tf
│       ├── outputs.tf
│       └── variables.tf
├── vault-infra/
│   ├── main.tf
│   └── variables.tf
├── .gitignore
└── README.md
```

---

## Lessons Learned

### Azure AD Replication Lag

When Vault attempts to create a service principal immediately after creating the app registration, Azure AD's eventual consistency model means the registration may not have propagated yet. The error:

```
error creating service principal: Resource '<uuid>' does not exist
or one of its queried reference-property objects are not present.
```

Resolution: configure the Vault Azure role with `application_object_id` pointing to an existing SP, issuing rotating secrets for that SP rather than creating entirely new ones each run.

### OIDC Audience Claims Require Exact Alignment

The `jwtGithubAudience` field in `vault-action` controls what GitHub puts in the `aud` claim. If omitted or mismatched, Vault rejects the token:

```
error validating token: invalid audience (aud) claim:
audience claim does not match any expected audience
```

### Tag vs Branch Subject Claims

| Trigger | Subject Claim Format |
|---|---|
| Branch push | `repo:ORG/REPO:ref:refs/heads/main` |
| Tag push | `repo:ORG/REPO:ref:refs/tags/v1.0.0` |
| Pull request | `repo:ORG/REPO:pull_request` |

Using `bound_claims_type: glob` with `sub: repo:ORG/REPO:*` accepts all three.

### AzureRM Provider v4.x Breaking Changes

Two breaking changes hit the AKS module when the pipeline downloaded the latest provider:

- `enable_auto_scaling` → renamed to `auto_scaling_enabled`
- `azure_active_directory_role_based_access_control`: `managed` removed, `tenant_id` now required

Lesson: always pin provider versions in `required_providers`.

### Never Commit tfvars Files

GitHub's push protection caught an Azure client secret in commit history and blocked the push. Resolution:

```bash
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch vault-infra/terraform.tfvars vault-infra/terraform.tfstate" \
  --prune-empty --tag-name-filter cat -- --all

git push origin main --force

# Rotate the exposed credential immediately
az ad sp credential reset --id <app-id>
```

The `.gitignore` must be committed before any file containing secrets.

---

## Interview Talking Points

Lead with the security architecture:

> "I built a private Terraform module library published to Terraform Cloud, secured with HashiCorp Vault issuing dynamic Azure credentials to the pipeline via GitHub OIDC. No Azure credentials are stored in GitHub secrets — Vault issues a service principal at the start of each pipeline run and revokes it when the TTL expires. The entire Vault configuration is itself managed as Terraform code."

Be ready to go deep on:

- **How Vault JWT auth works** — GitHub signs an OIDC token, Vault fetches GitHub's public keys from the discovery endpoint to verify the signature, then checks the `sub` claim against the bound claims on the role
- **Why dynamic credentials beat static secrets** — nothing to rotate, nothing stored at rest, automatic revocation, per-run audit trail
- **`terraform validate` vs `terraform plan`** — validate checks syntax without provider calls; plan calls the provider API to diff current vs desired state
- **Why a module registry matters** — enforces organizational standards, semantic versioning, tested building blocks, single place for provider upgrades
- **AzureRM v4.x changes** — demonstrates awareness of provider lifecycle and the importance of version pinning
- **What conventional commits give you** — readable history, enables automated changelog generation, signals engineering discipline to reviewers
