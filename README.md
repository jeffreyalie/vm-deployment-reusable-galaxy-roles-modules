# Infrastructure Architecture

* Infrastructure Architecture - VM deployment - Gitea Actions workflows - Terraform modules - Ansible roles / Galaxy
  - Local and reusable Gitea workflows, Terraform modules, and Ansible Galaxy roles
  - Gitea - Gitea Act Runner - Terraform - Ansible - LXD - SeaweedFS (S3-compatible storage) - OpenBao

# Infrastructure Secrets Architecture

* Infrastructure Secrets Architecture - Gitea Actions - Gitea Act Runner - Terraform - Ansible - LXD - SeaweedFS (S3) - OpenBao

## Summary

Deploy Ubuntu virtual machines on LXD using Terraform, configure them with Ansible, and orchestrate the workflow through Gitea Actions. GitHub is used as a backup mirror; it is not the CI/CD platform for this repository.

---

## Table of Contents

Overview
* [Summary](#summary)
* [Folder Structure](#folder-structure)
* [Infrastructure Architecture - Gitea - Terraform - Ansible - LXD - SeaweedFS - organization-level secrets](#infrastructure-architecture---gitea---terraform---ansible---lxd---seaweedfs---organization-level-secrets)
* [Infrastructure Architecture - Gitea - Terraform - Ansible - LXD - SeaweedFS - OpenBao](#infrastructure-architecture---gitea---terraform---ansible---lxd---seaweedfs---openbao)

Details
* [Prerequisites](#prerequisites)
* [Quick Steps to Deploy a VM](#quick-steps-to-deploy-a-vm)
* [Secrets & Variables](#secrets--variables)
* [Workflows](#workflows)
* [Terraform: Resource Model](#terraform-resource-model)
* [Ansible: Playbook & Roles](#ansible-playbook--roles)
* [End-to-End Deployment Flow](#end-to-end-deployment-flow)
* [Local Usage](#local-usage)
* [Destroying a VM](#destroying-a-vm)
* [Design Notes](#design-notes)
* [Created and Maintained By](#adminstructure-created-and-maintained-by)

---

## Summary

This repository provides an infrastructure-as-code solution that:

- Provisions Ubuntu VMs on LXD using Terraform and the in-repository `lxd-vm` module.
- Uses cloud-init to configure the VM hostname, network, Ansible account, SSH access, and initial packages.
- Configures VMs with a hybrid Ansible role strategy: local roles and reusable roles installed from self-hosted Gitea repositories.
- Separates Terraform state by environment and VM in the SeaweedFS S3-compatible backend.
- Runs automation through Gitea Actions workflows in `.gitea/workflows/`.
- Supports two credential-delivery patterns: OpenBao AppRole and Gitea organization/repository secrets.
- Uses GitHub as a backup repository mirror only. Gitea remains the source of CI/CD execution.

**Two workflow/secret strategies are present:**

| Strategy | Workflow files | Secret source | When to use |
|---|---|---|---|
| **OpenBao** | `*-openbao.yml` and reusable OpenBao callers | OpenBao KV v2, authenticated with Gitea secrets for AppRole | Centralized secret storage and runtime retrieval |
| **Gitea secrets** | `*-secrets.yml` and reusable secrets callers | Gitea Actions secrets | Alternative when credentials are managed directly by Gitea |

**Terraform module strategy:**

| Strategy | Source | Current status |
|---|---|---|
| **Local module** | `terraform/modules/lxd-vm/` | Active in both `dev` and `prod` environment configurations |
| Reusable Gitea module | `git::http://gitea.local/admin/reusable-modules.git//modules/lxd-vm?ref=main` | Documented as an available alternative, but commented out in both environment `main.tf` files |

**Ansible role strategy:**

| Strategy | Source | Roles |
|---|---|---|
| **Local** | `ansible/roles/` | `common`, `docker` |
| **Reusable Gitea Galaxy roles** | `ansible/requirements.yml` | `curl`, `vim`, `htop` |

---

## Folder Structure

The following reflects the repository's current layout:

```text
.
├── .gitea/
│   └── workflows/
│       ├── ansible-deploy-openbao.yml
│       ├── ansible-deploy-secrets.yml
│       ├── reusable-ansible-openbao.yml
│       ├── reusable-ansible-secrets.yml
│       ├── reusable-apply-openbao.yml
│       ├── reusable-apply-secret.yaml
│       ├── reusable-destroy.yaml
│       ├── terraform-apply-openbao.yml
│       ├── terraform-apply-secrets.yml
│       └── terraform-destroy.yaml
├── ansible/
│   ├── inventory.yml
│   ├── playbook.yml
│   ├── requirements.yml
│   └── roles/
│       ├── common/
│       │   └── tasks/
│       │       └── main.yml
│       └── docker/
│           └── tasks/
│               └── main.yml
└── terraform/
    ├── env/
    │   ├── dev/
    │   │   ├── backend.tf
    │   │   ├── dev01.tfvars
    │   │   ├── main.tf
    │   │   ├── outputs.tf
    │   │   ├── providers.tf
    │   │   └── variables.tf
    │   └── prod/
    │       ├── backend.tf
    │       ├── prod01.tfvars
    │       ├── main.tf
    │       ├── outputs.tf
    │       ├── providers.tf
    │       └── variables.tf
    └── modules/
        └── lxd-vm/
            ├── main.tf
            ├── outputs.tf
            ├── variables.tf
            └── cloud-init/
                ├── network-config.yaml.tftpl
                └── user-data.yaml
```

### Infrastructure Architecture - Gitea - Terraform - Ansible - LXD - SeaweedFS - organization-level secrets

```text
 Developer
    |
    | Push / pull request / workflow dispatch
    v
+------------------------------------------------+
| Gitea repository                               |
| Terraform, Ansible, .gitea/workflows           |
|                                                |
| Gitea organization secrets (alternate mode):  |
| LXD_ADDRESS                                    |
| LXD_CLIENT_CERT / LXD_CLIENT_KEY               |
| S3_ENDPOINT / S3_ACCESS_KEY / S3_SECRET_KEY    |
| ANSIBLE_SSH_PUBLIC_KEY                         |
| ANSIBLE_SSH_PRIVATE_KEY                        |
+------------------------+-----------------------+
                         |
                         v
+------------------------------------------------+
| Gitea Act Runner                               |
| Executes Gitea Actions workflows               |
|                                                |
| Terraform plan / apply / destroy               |
| Ansible lint / deploy                          |
+-----------+----------------------+-------------+
            |                      |
            | Terraform state      | Terraform resources
            v                      v
+----------------------+   +----------------------+
| SeaweedFS            |   | LXD host              |
| S3-compatible        |   | LXD API               |
| Terraform state      |   +----------+-----------+
+----------------------+              |
                                      v
                             +----------------------+
                             | Ubuntu VM            |
                             | cloud-init           |
                             | ansible user / SSH   |
                             +----------+-----------+
                                        ^
                                        |
                                   Ansible
```

### Infrastructure Architecture - Gitea - Terraform - Ansible - LXD - SeaweedFS - OpenBao

```text
 Developer
    |
    | Push / pull request / workflow dispatch
    v
+------------------------------------------------+
| Gitea repository                               |
| Terraform, Ansible, .gitea/workflows           |
|                                                |
| Gitea organization secrets:                    |
| VAULT_ADDR                                     |
| VAULT_ROLE_ID                                  |
| VAULT_SECRET_ID                                |
+------------------------+-----------------------+
                         |
                         v
+------------------------------------------------+
| Gitea Act Runner                               |
| Executes Gitea Actions workflows               |
| Authenticates to OpenBao using AppRole         |
+------------------------+-----------------------+
                         |
                         | OpenBao KV v2 reads
                         v
+------------------------------------------------+
| OpenBao                                        |
| homelab/data/lxd                               |
| homelab/data/seaweed                           |
| homelab/data/ansible                           |
+------------------------+-----------------------+
                         |
             +-----------+------------+
             |                        |
             v                        v
+----------------------+   +----------------------+
| SeaweedFS            |   | LXD host              |
| S3-compatible        |   | LXD API               |
| Terraform state      |   +----------+-----------+
+----------------------+              |
                                      v
                             +----------------------+
                             | Ubuntu VM            |
                             | cloud-init           |
                             | ansible user / SSH   |
                             +----------+-----------+
                                        ^
                                        |
                                   Ansible
```

---

## Prerequisites

| Requirement | Notes |
|---|---|
| LXD host | LXD API reachable by the Gitea Act Runner; client certificate authentication is used by the Terraform workflows |
| Gitea | Self-hosted Gitea instance; repository workflows are stored in `.gitea/workflows/` |
| Gitea Act Runner | Runner registered and configured to execute Gitea Actions workflows |
| OpenBao *(OpenBao strategy)* | KV v2 secrets and an AppRole configured for the runner |
| SeaweedFS | S3-compatible endpoint reachable by the runner |
| Terraform | Terraform CLI available in the runner environment |
| Ansible | Ansible and `ansible-galaxy` available in the runner environment |
| Supporting tools | `curl`, `jq`, `git`, and `nc`/netcat as required by the workflows |
| GitHub | Optional backup mirror; GitHub Actions are not used as this repository's CI/CD platform |

---

## Quick Steps to Deploy a VM

1. **Clone the repository from Gitea and create a feature branch**
   ```bash
   git clone http://gitea.local/admin/vm-deployment-reusable-galaxy-roles-modules.git
   cd vm-deployment-reusable-galaxy-roles-modules
   git checkout -b feature/<change-name>
   ```

2. **Create or update a `.tfvars` file** under `terraform/env/<environment>/`. Start from `dev01.tfvars` or `prod01.tfvars` and adjust the VM configuration. Do not place private keys or other secrets in committed `.tfvars` files.

3. **Run the required Gitea Actions workflow** from the Gitea repository's Actions interface. The current deployment workflows accept an environment (`dev` or `prod`) and a VM name matching the corresponding `.tfvars` filename.

4. **Review linting and validation results.** The deployment workflows call shared lint workflows from `admin/reusable-linting`.

5. **Deploy the VM** using the applicable Terraform apply workflow. Confirm that the selected environment and VM name match the intended `.tfvars` file.

6. **Configure the VM** using the applicable Ansible deploy workflow. The workflow reads the VM IP from Terraform state, waits for SSH, installs the Galaxy roles, and runs `ansible/playbook.yml`.

7. **Destroy the VM only when required.** Use the destroy workflow and provide the required `confirm_destroy` value of `yes`.

> The repository currently contains manual-dispatch deployment workflows. Do not assume that the older `terraform-check`, `terraform-plan`, or `ansible-check` workflow files described in previous documentation still exist.

---

## Secrets & Variables

The workflows support two secret-delivery approaches. Use the approach corresponding to the workflow you run.

### Strategy 1 — OpenBao

The OpenBao workflows authenticate with AppRole. Configure these Gitea Actions secrets:

| Name | Type | Description |
|---|---|---|
| `VAULT_ADDR` | Secret | OpenBao server URL |
| `VAULT_ROLE_ID` | Secret | AppRole Role ID |
| `VAULT_SECRET_ID` | Secret | AppRole Secret ID |

The workflows retrieve the following values from OpenBao KV v2:

| OpenBao KV v2 path | Values used by automation |
|---|---|
| `homelab/data/lxd` | LXD address and client certificate/key values used by the Terraform deployment workflow |
| `homelab/data/seaweed` | `endpoint`, `access_key`, `secret_key` for the SeaweedFS S3 backend |
| `homelab/data/ansible` | `ssh_private_key` for Ansible SSH access; the stored public key may also be used by VM provisioning |

The Ansible OpenBao workflow logs in through `/v1/auth/approle/login`, obtains a client token, and reads the SeaweedFS and Ansible secrets at runtime. The AppRole credentials are the only OpenBao authentication values that need to be passed to that workflow as Gitea secrets.

### Strategy 2 — Gitea secrets

The alternate workflows read credentials directly from Gitea Actions secrets. Configure the values required by the selected workflow:

| Name | Description | Used for |
|---|---|---|
| `LXD_ADDRESS` | LXD API address | Terraform provider |
| `LXD_CLIENT_CERT` | LXD client certificate | Terraform provider authentication |
| `LXD_CLIENT_KEY` | LXD client private key | Terraform provider authentication |
| `S3_ENDPOINT` | SeaweedFS S3 endpoint | Terraform backend and plan archive operations |
| `S3_ACCESS_KEY` | SeaweedFS access key | S3 authentication |
| `S3_SECRET_KEY` | SeaweedFS secret key | S3 authentication |
| `ANSIBLE_SSH_PUBLIC_KEY` | SSH public key for the `ansible` account | Terraform/cloud-init VM provisioning |
| `ANSIBLE_SSH_PRIVATE_KEY` | SSH private key for the `ansible` account | Ansible runner SSH access |

The exact set of secrets required depends on the workflow. For example, the Ansible secrets workflow needs S3 credentials to read Terraform state and the Ansible private key to connect to the VM. Terraform apply and destroy workflows also need the LXD and public-key inputs.

### Terraform and S3 backend settings

The environment backend files contain an empty S3 backend declaration:

```hcl
terraform {
  backend "s3" {}
}
```

The workflows generate a `backend.hcl` file at runtime. The current settings include:

| Setting | Value |
|---|---|
| S3 bucket | `tfstate` |
| Region | `us-east-1` |
| State key | `state/<environment>/<vm_name>/terraform.tfstate` |
| Endpoint | Retrieved from OpenBao or `S3_ENDPOINT` |
| Path-style addressing | Enabled |
| State locking | `use_lockfile = true` |

Credentials are supplied through the standard AWS environment variables:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_DEFAULT_REGION
```

The endpoint and credentials are not stored in the backend configuration committed to the repository.

---

## Workflows

All repository caller workflows live in `.gitea/workflows/`. Gitea is the CI/CD platform; GitHub is only the backup mirror.

The current repository contains the following workflow files:

| Workflow file | Purpose |
|---|---|
| `ansible-deploy-openbao.yml` | Runs linting, retrieves runtime credentials from OpenBao, reads the VM IP from Terraform state, and deploys Ansible |
| `ansible-deploy-secrets.yml` | Ansible deployment using Gitea Actions secrets |
| `reusable-ansible-openbao.yml` | Calls the shared Ansible deployment workflow and passes OpenBao AppRole secrets |
| `reusable-ansible-secrets.yml` | Ansible deployment caller for the Gitea-secrets approach |
| `reusable-apply-openbao.yml` | Reusable Terraform apply caller using OpenBao credentials |
| `reusable-apply-secret.yaml` | Reusable Terraform apply caller using Gitea secrets |
| `reusable-destroy.yaml` | Reusable destroy workflow/caller |
| `terraform-apply-openbao.yml` | Terraform apply workflow using OpenBao |
| `terraform-apply-secrets.yml` | Terraform apply workflow using Gitea secrets |
| `terraform-destroy.yaml` | Terraform destroy workflow with a confirmation gate and saved plan archive |

### Shared lint workflows

The OpenBao Ansible deployment workflow calls shared lint workflows from:

```yaml
uses: admin/reusable-linting/.gitea/workflows/lint.yaml@main
uses: admin/reusable-linting/.gitea/workflows/terraform_lint.yaml@main
uses: admin/reusable-linting/.gitea/workflows/ansible_lint.yaml@main
```

These are Gitea reusable workflow references. They are not GitHub Actions workflow references.

### `ansible-deploy-openbao.yml` — Ansible Deploy

**Trigger:** `workflow_dispatch`

Inputs:

| Input | Description | Example |
|---|---|---|
| `environment` | Environment directory | `dev` or `prod` |
| `vm_name` | Must match a `.tfvars` filename | `dev01`, `prod01` |

The workflow:

1. Validates that the requested `.tfvars` file exists.
2. Calls the shared YAML, Terraform, and Ansible lint workflows.
3. Installs roles listed in `ansible/requirements.yml`.
4. Authenticates to OpenBao using AppRole.
5. Retrieves SeaweedFS S3 credentials and the Ansible SSH private key.
6. Generates the S3 backend configuration and initializes Terraform.
7. Reads `vm_ip` from Terraform output.
8. Waits for SSH connectivity.
9. Creates an inventory file and runs `ansible/playbook.yml`.

### `ansible-deploy-secrets.yml` — Ansible Deploy with Gitea Secrets

**Trigger:** `workflow_dispatch`

Uses the same environment and VM-name inputs. Instead of retrieving credentials from OpenBao, it reads the S3 endpoint and keys and the Ansible SSH private key from Gitea Actions secrets. It then initializes the backend, reads the VM IP, waits for SSH, creates an inventory file, and runs the Ansible playbook.

### `terraform-apply-openbao.yml` and `terraform-apply-secrets.yml` — Terraform Apply

**Trigger:** `workflow_dispatch`

These workflows apply the Terraform configuration for the selected environment and VM. The OpenBao variant obtains required credentials through OpenBao; the secrets variant reads the corresponding values from Gitea Actions secrets.

The environment directory and state key are derived from the workflow inputs:

```text
Working directory: terraform/env/<environment>
TFVARS file:       <vm_name>.tfvars
State key:         state/<environment>/<vm_name>/terraform.tfstate
```

### `reusable-apply-openbao.yml` and `reusable-apply-secret.yaml` — Reusable Apply Callers

These files provide reusable/caller workflow entry points for the OpenBao and Gitea-secrets deployment paths. They pass the deployment inputs and relevant secrets to shared workflows.

### `terraform-destroy.yaml` — Terraform Destroy

**Trigger:** `workflow_dispatch`

Inputs:

| Input | Description |
|---|---|
| `environment` | `dev` or `prod` |
| `vm_name` | VM whose state and `.tfvars` file are selected |
| `confirm_destroy` | Must be exactly `yes` to proceed |

The workflow:

1. Checks the confirmation value and validates the `.tfvars` file.
2. Initializes Terraform using the VM-specific state key.
3. Creates and displays a destroy plan.
4. Archives the plan and Terraform lock file.
5. Uploads the archive to SeaweedFS.
6. In the destroy job, downloads and extracts the saved plan.
7. Applies the saved plan and removes the uploaded archive after success.

Plan archives use the following object path pattern:

```text
tfstate/plan/<environment>/<vm_name>/<vm_name>.tgz
```

### `reusable-destroy.yaml` — Reusable Destroy Workflow

This workflow file is part of the repository's reusable destroy workflow set. Review its current inputs and caller relationship before changing the destroy workflow contract.

---

## Terraform: Resource Model

### Module Strategy

Each environment root module (`terraform/env/<environment>/main.tf`) calls the `lxd-vm` module.

**Current active configuration — local module:**

```hcl
module "vm" {
  source = "../../modules/lxd-vm"

  vm_name                = var.vm_name
  domain                 = var.domain
  os_type                = var.os_type
  environment            = var.environment
  ansible_ssh_public_key = var.ansible_ssh_public_key
  lxd_address            = var.lxd_address
  image                  = var.image
  network                = var.network
  storage_pool           = var.storage_pool
  disk_size              = var.disk_size
  cpu_count              = var.cpu_count
  memory_size            = var.memory_size
  nameservers            = var.nameservers
  static_ip              = var.static_ip
  gateway                = var.gateway
}
```

Both `dev/main.tf` and `prod/main.tf` currently use this local module path.

**Alternative — reusable module from Gitea:**

The following source is present as a commented-out option in both environment configurations:

```hcl
source = "git::http://gitea.local/admin/reusable-modules.git//modules/lxd-vm?ref=main"
```

To use the shared module, deliberately switch the `source` value in the environment's `main.tf` and verify that the shared module's inputs and outputs remain compatible. The active configuration should be treated as the source of truth.

### VM Configuration

The environment `.tfvars` files define VM sizing and platform values. The module accepts:

- `vm_name`, `environment`, and `os_type` for VM naming.
- `domain` for the VM DNS domain.
- `image`, `network`, and `storage_pool` for the LXD instance.
- `disk_size`, `cpu_count`, and `memory_size` for resource sizing.
- Optional `static_ip`, `gateway`, and `nameservers` for static network configuration.
- `lxd_address` and `ansible_ssh_public_key` as injected Terraform variables.

The current example files use the Ubuntu 26.04 VM image, `lxdbr0`, the `default` storage pool, a 10 GiB disk, 2 CPUs, and 2 GiB memory.

### VM Naming Convention

The module constructs the VM name from the environment, OS type, and VM name:

```text
<environment>-<os_type>-<vm_name>
```

For example:

```text
dev-ubuntu-vm-dev01
prod-ubuntu-vm-prod01
```

### State Backend Path

Terraform state is stored in the SeaweedFS S3-compatible backend:

```text
s3://tfstate/state/<environment>/<vm_name>/terraform.tfstate
```

Each VM has an independent state key. This keeps the state for one VM separate from other VMs and environments.

### cloud-init

The `terraform/modules/lxd-vm/cloud-init/` templates are used to configure the VM at creation time. The module includes:

- `user-data.yaml` for cloud-init user and system configuration.
- `network-config.yaml.tftpl` for templated network configuration.

The cloud-init configuration creates the `ansible` user and configures SSH access using the public key supplied to Terraform. The VM is then available for Ansible configuration.

### tfvars Files

Each environment has an example variable file:

- `terraform/env/dev/dev01.tfvars`
- `terraform/env/prod/prod01.tfvars`

The development example uses DHCP by leaving `static_ip` unset. The production example demonstrates static IPv4 configuration with `static_ip`, `gateway`, and `nameservers`.

Do not commit private keys, access keys, or other secret values in `.tfvars` files. Supply sensitive values through the selected Gitea secrets or OpenBao workflow path.

---

## Ansible: Playbook & Roles

This repository uses a hybrid Ansible role strategy: local roles are maintained in this repository, while reusable utility roles are installed from self-hosted Gitea repositories.

### Inventory

`ansible/inventory.yml` reads the target VM address from the `VM_IP` environment variable:

```yaml
all:
  children:
    lxd_vms:
      hosts:
        target_vm:
          ansible_host: "{{ lookup('env', 'VM_IP') }}"
```

The deployment workflows currently generate a temporary inventory after obtaining the VM IP from Terraform output.

### Playbook

`ansible/playbook.yml` runs the roles in this order:

| Role | Source | Tag | Purpose |
|---|---|---|---|
| `common` | Local: `ansible/roles/common/` | `common` | Base operating-system configuration |
| `docker` | Local: `ansible/roles/docker/` | `docker` | Docker configuration |
| `curl` | Gitea Galaxy role | `curl` | Installs/configures curl |
| `vim` | Gitea Galaxy role | `vim` | Installs/configures vim |
| `htop` | Gitea Galaxy role | `htop` | Installs/configures htop |

The playbook runs with privilege escalation (`become: true`) and gathers facts.

### Galaxy Roles (`ansible/requirements.yml`)

The reusable roles are sourced from Gitea:

```yaml
roles:
  - name: curl
    src: http://gitea.local/admin/reusable-ansible-galaxy-role-curl.git
    scm: git
    version: main

  - name: vim
    src: http://gitea.local/admin/reusable-ansible-galaxy-role-vim.git
    scm: git
    version: main

  - name: htop
    src: http://gitea.local/admin/reusable-ansible-galaxy-role-htop.git
    scm: git
    version: main
```

Install them with:

```bash
ansible-galaxy role install --force -r ansible/requirements.yml
```

The roles currently track the `main` branch. For more controlled releases, use version tags or commit references after confirming that the roles support them.

### Local Roles

Local roles are maintained under `ansible/roles/`:

- `common`: common VM configuration.
- `docker`: Docker installation and configuration.

Use local roles for configuration that is specific to this VM deployment repository. Use reusable Gitea Galaxy roles for functionality shared across multiple repositories.

---

## End-to-End Deployment Flow

```text
1. Create or edit a .tfvars file under terraform/env/<environment>/
2. Push the change to the Gitea repository
3. Run the appropriate Gitea Actions workflow
   └─ Shared lint workflows are called where configured
4. Select the environment and VM name
5. Workflow retrieves credentials from OpenBao or Gitea secrets
6. Terraform initializes the SeaweedFS backend
   └─ state/<environment>/<vm_name>/terraform.tfstate
7. Terraform applies the LXD VM configuration
   └─ local terraform/modules/lxd-vm module is active
8. cloud-init prepares the VM and Ansible SSH account
9. Ansible deployment reads the VM IP from Terraform state
   └─ waits for SSH and installs roles from ansible/requirements.yml
10. ansible/playbook.yml applies local and reusable roles
```

---

## Local Usage

The following is a general local execution outline. Provide the same backend and Terraform variables that the Gitea workflow normally supplies.

```bash
# 1. Copy an environment example
cp terraform/env/dev/dev01.tfvars terraform/env/dev/dev02.tfvars

# 2. Set the required Terraform variables
export TF_VAR_lxd_address="https://<lxd-host>:8443"
export TF_VAR_ansible_ssh_public_key="ssh-ed25519 AAAA..."
export TF_VAR_environment="dev"
export TF_VAR_vm_name="dev02"

# 3. Export SeaweedFS credentials
export AWS_ACCESS_KEY_ID="<S3 access key>"
export AWS_SECRET_ACCESS_KEY="<S3 secret key>"
export AWS_DEFAULT_REGION="us-east-1"

# 4. Initialize Terraform from the environment directory
cd terraform/env/dev

cat > backend.hcl <<'EOF'
bucket = "tfstate"
key    = "state/dev/dev02/terraform.tfstate"
region = "us-east-1"

endpoints = { s3 = "<SeaweedFS S3 endpoint>" }

use_path_style              = true
use_lockfile                = true
skip_credentials_validation = true
skip_requesting_account_id  = true
skip_metadata_api_check     = true
skip_region_validation      = true
skip_s3_checksum            = true
EOF

terraform init -backend-config=backend.hcl

# 5. Plan and apply
terraform plan -var-file="dev02.tfvars"
terraform apply -var-file="dev02.tfvars"

# 6. Read the VM IP
terraform output -raw vm_ip

# 7. Install reusable Ansible roles from Gitea
ansible-galaxy role install --force -r ../../../ansible/requirements.yml

# 8. Run Ansible
export VM_IP="$(terraform output -raw vm_ip)"
ansible-playbook \
  -i ../../../ansible/inventory.yml \
  ../../../ansible/playbook.yml \
  -u ansible \
  --private-key ~/.ssh/id_ed25519
```

For local Ansible execution, ensure the `ansible` user has the matching public key installed on the VM and that the private key is available locally with restrictive file permissions.

---

## Destroying a VM

Use the Gitea Actions `terraform-destroy.yaml` workflow when you want the workflow to create, preserve, and apply a destroy plan. The workflow requires:

- `environment`: `dev` or `prod`
- `vm_name`: the VM whose `.tfvars` file and state key should be used
- `confirm_destroy`: exactly `yes`

The workflow uploads the generated plan archive to SeaweedFS, downloads it in the destroy job, applies the saved plan, and removes the archive after success.

For a local destroy, initialize the correct backend and run:

```bash
cd terraform/env/dev
terraform destroy -var-file="dev02.tfvars"
```

Always verify the selected environment, VM name, and state key before destroying infrastructure.

---

## Design Notes

This repository is a client of the shared Gitea automation and infrastructure components. The repository owns its environment configuration and local Terraform module, while reusable workflows and Ansible Galaxy roles are sourced from shared Gitea repositories.

| Concern | Current configuration | Alternative / notes |
|---|---|---|
| **CI/CD** | Gitea Actions in `.gitea/workflows/` | GitHub is a backup mirror, not the workflow execution platform |
| **Lint workflows** | `admin/reusable-linting` | Shared reusable Gitea workflows |
| **Terraform module** | `terraform/modules/lxd-vm/` | Reusable Gitea module reference is currently commented out |
| **Ansible roles** | Local `common` and `docker`; Gitea Galaxy `curl`, `vim`, `htop` | Install Galaxy roles from `ansible/requirements.yml` |
| **Secrets** | OpenBao KV v2 or Gitea Actions secrets | Select the workflow matching the credential strategy |
| **Terraform state** | SeaweedFS S3-compatible backend, bucket `tfstate` | One state key per environment and VM |

**When to use the reusable Terraform module:**

The environment `main.tf` files currently use the in-repository module at `../../modules/lxd-vm`. The reusable Gitea module source is present as a commented-out line. Switch to the reusable module only when you intentionally want to consume the shared module and have checked that its interface matches the environment configuration.

**When to use local Ansible roles instead of Galaxy:**

Keep roles such as `common` and `docker` local when they are tightly coupled to this repository's VM lifecycle. Use Gitea Galaxy roles for reusable utilities that are shared across projects.

**Natural evolution paths when ready to scale:**

- Pin reusable Ansible roles to release tags or commit references instead of tracking `main`.
- Promote additional stable local roles into dedicated Gitea Galaxy repositories.
- Move additional Terraform functionality into shared modules when there is a clear reuse case.
- Keep OpenBao as the central source for infrastructure credentials and minimize long-lived secrets in Gitea.
- Keep GitHub synchronized as a backup mirror while continuing to run CI/CD from Gitea.

---
## adminstructure Created and Maintained By

**Ali Ahmed**  
Building adminstructure, automation, and DevOps workflows

**Contact**

[![GitHub](https://img.shields.io/badge/GitHub-%20ali%20ahmed-black?style=for-the-badge&logo=github)](https://github.com/jeffreyalie)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%20ali%20ahmed-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/ali-ahmed-261755252/)
---
