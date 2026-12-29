# Infrastructure Architecture: VM Deployment on LXD

Deploy Ubuntu 26.04 virtual machines on LXD with Terraform, then configure them with Ansible roles, all driven by self-hosted **Gitea Actions**.

The pipelines cover two ways of handling secrets (Gitea org secrets or OpenBao) and two ways of writing workflows (inline in this repo or calling shared reusable workflows).

> Workflows live in `.gitea/workflows/` and reference repos under `admin/` on `gitea.local`. The GitHub links below are copies of those repos.

## Contents

- [Components](#components)
- [Folder structure](#folder-structure)
- [Architecture](#architecture)
- [Workflows](#workflows)
- [Prerequisites](#prerequisites)
- [Secrets](#secrets)
- [Deploy a VM](#deploy-a-vm)
- [Terraform](#terraform)
- [Ansible](#ansible)
- [Local usage](#local-usage)
- [Known issues](#known-issues)

## Components

| Component | Used here | Source |
|---|---|---|
| Reusable deploy workflows | `reusable-*` callers | [reusable-workflows-vm-deployment](https://github.com/jeffreyalie/reusable-workflows-vm-deployment) |
| Reusable lint workflows | All workflows except destroy | [reusable-linting](https://github.com/jeffreyalie/reusable-linting) |
| Terraform module `lxd-vm` | Local copy (active) | `terraform/modules/lxd-vm/` |
| Terraform module `lxd-vm` | Shared copy (commented out in `main.tf`) | [reusable-modules](https://github.com/jeffreyalie/reusable-modules) |
| Galaxy role `curl` | `ansible/requirements.yml` | [reusable-ansible-galaxy-role-curl](https://github.com/jeffreyalie/reusable-ansible-galaxy-role-curl) |
| Galaxy role `vim` | `ansible/requirements.yml` | [reusable-ansible-galaxy-role-vim](https://github.com/jeffreyalie/reusable-ansible-galaxy-role-vim) |
| Galaxy role `htop` | `ansible/requirements.yml` | [reusable-ansible-galaxy-role-htop](https://github.com/jeffreyalie/reusable-ansible-galaxy-role-htop) |
| Local roles `common`, `docker` | `ansible/playbook.yml` | `ansible/roles/` |

## Folder structure

```text
.
├── .gitea/workflows/
│   ├── terraform-apply-secrets.yml      # inline: plan + apply, org secrets
│   ├── terraform-apply-openbao.yml      # inline: plan + apply, OpenBao
│   ├── terraform-destroy.yaml           # inline: destroy, org secrets
│   ├── ansible-deploy-secrets.yml       # inline: deploy roles, org secrets
│   ├── ansible-deploy-openbao.yml       # inline: deploy roles, OpenBao
│   ├── reusable-apply-secret.yaml       # caller: plan + apply, org secrets
│   ├── reusable-apply-openbao.yml       # caller: plan + apply, OpenBao
│   ├── reusable-destroy.yaml            # caller: destroy, org secrets
│   ├── reusable-ansible-secrets.yml     # caller: deploy roles, org secrets
│   └── reusable-ansible-openbao.yml     # caller: deploy roles, OpenBao
├── ansible/
│   ├── inventory.yml                    # VM_IP-based inventory (not used by workflows)
│   ├── playbook.yml                     # local + Galaxy roles
│   ├── requirements.yml                 # Galaxy roles from gitea.local
│   └── roles/
│       ├── common/tasks/main.yml
│       └── docker/tasks/main.yml
├── terraform/
│   ├── env/
│   │   ├── dev/
│   │   │   ├── backend.tf               # empty S3 backend, configured at init
│   │   │   ├── providers.tf             # LXD provider
│   │   │   ├── main.tf                  # calls ../../modules/lxd-vm
│   │   │   ├── variables.tf
│   │   │   ├── outputs.tf
│   │   │   └── dev01.tfvars
│   │   └── prod/                        # same layout, with prod01.tfvars
│   └── modules/lxd-vm/
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       └── cloud-init/
│           ├── network-config.yaml.tftpl
│           └── user-data.yaml
├── .gitignore
├── .yamllint.yaml
├── Makefile                             # lint-yaml, lint-action, lint-helm
└── README.md
```

## Architecture

```mermaid
flowchart TD
    dev[Developer] -->|Run workflow| gitea[Gitea Actions]
    gitea --> runner[Act runner]
    secrets[(Gitea org secrets<br/>or OpenBao)] --> runner
    shared[Shared workflows and Galaxy roles<br/>on gitea.local] --> runner
    runner -->|state and saved plan| s3[(SeaweedFS S3<br/>bucket: tfstate)]
    runner -->|Terraform, HTTPS 8443| lxd[LXD / KVM]
    lxd --> vm[Ubuntu 26.04 VM]
    runner -->|Ansible over SSH| vm
```

## Workflows

All workflows are started manually (`workflow_dispatch`).

| Task | Secrets | Inline | Reusable caller | Shared workflow called |
|---|---|---|---|---|
| Plan + apply | Org | `terraform-apply-secrets.yml` | `reusable-apply-secret.yaml` | `terraform-apply-secrets.yml` |
| Plan + apply | OpenBao | `terraform-apply-openbao.yml` | `reusable-apply-openbao.yml` | `terraform-apply-openbao.yml` |
| Ansible deploy | Org | `ansible-deploy-secrets.yml` | `reusable-ansible-secrets.yml` | `ansible-secrets.yml` |
| Ansible deploy | OpenBao | `ansible-deploy-openbao.yml` | `reusable-ansible-openbao.yml` | `ansible-openbao.yml` ([see known issues](#known-issues)) |
| Destroy | Org | `terraform-destroy.yaml` | `reusable-destroy.yaml` | `terraform-destroy.yml` |

There is no OpenBao destroy workflow.

### Inputs

| Input | Values | Used by |
|---|---|---|
| `environment` | `dev` or `prod` | all |
| `vm_name` | name of a tfvars file without extension, e.g. `dev01` | all |
| `confirm_destroy` | `yes` | destroy only |

### Job order

| Task | Jobs |
|---|---|
| Plan + apply | tfvars check → YAML/Actions lint → Terraform lint → plan → apply |
| Ansible deploy | tfvars check → YAML/Actions lint → Terraform lint → Ansible lint → deploy |
| Destroy | tfvars check → destroy plan → destroy |

- **Plan and apply:** the plan is printed, uploaded to `tfstate/plan/<env>/<vm_name>/<vm_name>.tgz`, downloaded by the apply job, applied, then deleted. Apply follows automatically, with no approval pause.
- **Ansible deploy:** installs Galaxy roles, reads `vm_ip` from Terraform state, waits up to 200s for SSH, builds `inventory.ini`, runs `ansible/playbook.yml`.

## Prerequisites

- LXD host with VM support, API on port `8443`, and a trusted client certificate
- An `ubuntu-26.04-vm` image, a `default` storage pool and the `lxdbr0` network (or change the tfvars)
- SeaweedFS S3 endpoint with a `tfstate` bucket
- Gitea with an Actions runner that can reach LXD, SeaweedFS and the VMs
- Runner tools: `terraform` (1.5+, with S3 lockfile support, i.e. 1.10+), `tflint`, `ansible`, `ansible-lint`, `yamllint`, `actionlint`, `git`, `curl`, `jq`, `nc`
- The shared repos available under `admin/` on `gitea.local`
- OpenBao (only for the OpenBao workflows)

Most tool install steps in the workflows are commented out, so the runner image needs to provide them.

## Secrets

### Gitea org secrets

| Secret | Plan/apply | Destroy | Ansible |
|---|:-:|:-:|:-:|
| `S3_ENDPOINT`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` | ✓ | ✓ | ✓ |
| `LXD_ADDRESS`, `LXD_CLIENT_CERT`, `LXD_CLIENT_KEY` | ✓ | ✓ | |
| `ANSIBLE_SSH_PUBLIC_KEY` | ✓ | ✓ | |
| `ANSIBLE_SSH_PRIVATE_KEY` | | | ✓ |

`LXD_ADDRESS` is the host or IP only. The provider adds `https://` and `:8443`.

### OpenBao

Set only `VAULT_ADDR`, `VAULT_ROLE_ID` and `VAULT_SECRET_ID` (AppRole) in Gitea. The rest is read from KV v2:

| Path | Keys |
|---|---|
| `homelab/data/lxd` | `address`, `client_cert`, `client_key` |
| `homelab/data/seaweed` | `endpoint`, `access_key`, `secret_key` |
| `homelab/data/ansible` | `ssh_public_key`, `ssh_private_key` |

## Deploy a VM

1. Copy a tfvars file, e.g. `terraform/env/dev/dev01.tfvars` to `dev02.tfvars`, and adjust it.
2. Commit and push.
3. In Gitea → Actions, run one **plan + apply** workflow with `environment=dev` and `vm_name=dev02`.
4. Run one **Ansible deploy** workflow with the same inputs.
5. To remove the VM, run a **destroy** workflow and type `yes`.

## Terraform

### Module source

Both environments use the local module. To switch to the shared one, change `source` in `terraform/env/<env>/main.tf`:

```hcl
# source = "../../modules/lxd-vm"
source = "git::http://gitea.local/admin/reusable-modules.git//modules/lxd-vm?ref=main"
```

### Example tfvars

```hcl
os_type      = "ubuntu-vm"
image        = "ubuntu-26.04-vm"
network      = "lxdbr0"
storage_pool = "default"
disk_size    = "10GiB"
cpu_count    = 2
memory_size  = "2GiB"
domain       = "jeffrey.com"      # default: local

# Omit these three for DHCP
static_ip    = "10.206.213.5/24"
gateway      = "10.206.213.1"     # required with static_ip
nameservers  = ["10.206.213.250", "8.8.8.8", "1.1.1.1"]
```

`lxd_address`, `ansible_ssh_public_key`, `environment` and `vm_name` are passed in by the workflow as `TF_VAR_*`.

### Naming, state and outputs

- LXD instance name: `<environment>-<os_type>-<vm_name>`, e.g. `dev-ubuntu-vm-dev01`
- Guest hostname: `<vm_name>`, FQDN `<vm_name>.<domain>`
- State key: `tfstate/state/<environment>/<vm_name>/terraform.tfstate`, with S3 lockfile
- Outputs: `vm_name`, `vm_ip`, `vm_mac_address`, `ansible_ssh_command`

### cloud-init

- Creates an `ansible` user with key-only login and passwordless sudo
- Upgrades packages and installs `curl`, `wget`, `git`, `python3`, `python3-pip`, `openssh-server`, `ca-certificates`, `net-tools`
- Disables root and password SSH login
- Configures DHCP or a static IP on the `en*` interface

## Ansible

The playbook updates the apt cache, then applies these roles in order. Each role has a tag of the same name.

| Role | Type | Does | Variables (defaults) |
|---|---|---|---|
| `common` | Local | Installs `unzip`, `git`, `ca-certificates` | |
| `docker` | Local | Installs Docker CE and enables the service | |
| `curl` | Galaxy | Manages `curl` | `curl_package: curl`, `curl_state: present` |
| `vim` | Galaxy | Manages `vim` | `vim_package: vim`, `vim_state: present` |
| `htop` | Galaxy | Manages `htop` | `htop_package: htop`, `htop_state: present` |

Galaxy roles are installed with `--force` from their `main` branch. Pin `version:` to a tag or commit for repeatable production runs.

## Local usage

Put the LXD client certificate and key in `~/.config/lxc/client.crt` and `client.key`, then:

```bash
cd terraform/env/dev

export AWS_ACCESS_KEY_ID="<access-key>"
export AWS_SECRET_ACCESS_KEY="<secret-key>"
export TF_VAR_lxd_address="<lxd-host>"
export TF_VAR_ansible_ssh_public_key="ssh-ed25519 AAAA..."
export TF_VAR_environment="dev"
export TF_VAR_vm_name="dev02"

cat > backend.hcl <<EOT
bucket = "tfstate"
key    = "state/dev/dev02/terraform.tfstate"
region = "us-east-1"
endpoints = { s3 = "http://<seaweed-host>:<port>" }

use_path_style              = true
use_lockfile                = true
skip_credentials_validation = true
skip_requesting_account_id  = true
skip_metadata_api_check     = true
skip_region_validation      = true
skip_s3_checksum            = true
EOT

terraform init -backend-config=backend.hcl
terraform plan -var-file=dev02.tfvars -out=tfplan
terraform apply tfplan
VM_IP=$(terraform output -raw vm_ip)

cd ../../..
ansible-galaxy role install --force -r ansible/requirements.yml
ansible-playbook -i "$VM_IP," -u ansible --private-key ~/.ssh/id_ed25519 ansible/playbook.yml
```

Use `terraform init -reconfigure` when switching to another VM, since each has its own state key.

Destroy:

```bash
cd terraform/env/dev
terraform destroy -var-file=dev02.tfvars
```

## Known issues

- `reusable-ansible-openbao.yml` calls the shared `ansible-secrets.yml` but passes Vault secrets. It should call `ansible-openbao.yml`.
- The shared Terraform lint runs in `terraform/`, which has no `.tf` files, and `fmt` is not recursive. It does not check `env/` or `modules/`.
- `actionlint` only matches `*.yml`, so the three `.yaml` workflows are skipped.
- The `docker` role uses Docker's `jammy` repository, while the VMs run Ubuntu 26.04.

## Created and maintained by

**Ali Ahmed**  
Building infrastructure, automation, and DevOps workflows

[![GitHub](https://img.shields.io/badge/GitHub-%20ali%20ahmed-black?style=for-the-badge&logo=github)](https://github.com/jeffreyalie)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%20ali%20ahmed-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/ali-ahmed-261755252/)
