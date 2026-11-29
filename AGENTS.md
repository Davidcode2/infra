# AGENTS.md - Infrastructure Repository

This repository defines Jakob's cloud infrastructure as code. Everything is automated and repeatable.

## 🎯 Philosophy

**Everything as Code.** All infrastructure is version-controlled and declarative. No manual clicking in cloud consoles.

**GitOps with ArgoCD.** Applications are deployed and managed through ArgoCD, which watches the app-of-apps repository.

**Hybrid Architecture.** K3s cluster for modern workloads + legacy Docker containers on a single VM (being migrated).

## ⚠️ CRITICAL: Terraform Execution Policy

**AI AGENTS MUST NEVER RUN TERRAFORM COMMANDS.**

Terraform manages production infrastructure and requires:
- Specific AWS credentials with elevated permissions
- Human review before making changes
- Understanding of the full infrastructure context

**Agent Responsibility:**
- Provide exact commands for the user to copy and run
- Target specific resources (never run full `terraform apply`)
- Explain what each command does and why it's needed
- Wait for user confirmation before suggesting next steps

**User Responsibility:**
- Review all commands before executing
- Ensure proper AWS credentials are configured locally
- Run commands manually and verify output
- Never copy-paste without understanding

**When is local Terraform needed?**
The CI pipeline (`terraform-ci-role`) **cannot modify its own IAM permissions**. This security constraint means:
- Adding new SSM parameter paths → Requires local admin execution
- Modifying IAM roles/policies → Requires local admin execution
- Standard resource changes (parameters, DNS, etc.) → Done via CI pipeline automatically

## 📦 Repository Structure

```
infra/
├── terraform/          # Infrastructure provisioning (Hetzner, DNS)
│   ├── main.tf        # Provider config, server provisioning
│   ├── global/dns/    # DNS records for all domains
│   └── projects/      # Project-specific infra
├── ansible/           # Server configuration & k3s setup
│   ├── playbooks/     # Orchestration playbooks
│   └── roles/         # Reusable roles (k3s-ha, nginx)
└── reverse_proxy/     # Legacy Docker-based nginx reverse proxy
    ├── nginx.conf
    └── docker-compose.yml
```

## ☁️ Cloud Architecture

### Servers (Hetzner Cloud)

**Production K3s Cluster** (3 nodes):
- `k8s-node-1`, `k8s-node-2`, `k8s-node-3`
- Type: CX23 (4 vCPU, 8GB RAM, 80GB SSD)
- Location: Nuremberg (nbg1)
- Private network: 10.0.1.0/24
- HA k3s control plane across all 3 nodes

**Legacy VM** (1 node):
- `ubuntu-4gb-nbg1-1`
- Type: CX23 (2 vCPU, 4GB RAM, 40GB SSD)
- Runs Docker containers (being migrated to k8s)
- Hosts the reverse proxy for legacy apps
- This is where OpenClaw (me) currently runs

### DNS

Managed via Terraform in `global/dns/`:
- `jakob-lingel.dev` and subdomains
- `schluesselmomente-freiburg.de`
- `immo.jakob-lingel.dev`
- `mimis-kreativstudio.de`

### Security

**Hetzner Cloud Firewalls:**
- **k8s-cluster-firewall** - Applied to all 3 k8s nodes
  - Allows: SSH (22), HTTP (80), HTTPS (443), K8s API (6443), ICMP
  - Allows: All traffic within private network (10.0.0.0/16)
  - Default: Deny all other inbound traffic
- **legacy-vm-firewall** - Applied to ubuntu-4gb-nbg1-1
  - Allows: SSH (22), HTTP (80), HTTPS (443), ICMP
  - Default: Deny all other inbound traffic

All outbound traffic is allowed by default (servers need to reach external services).

## 🔧 Terraform Patterns

### Provider Setup
Three cloud providers:
- **Hetzner** (hcloud) - Primary compute
- **DigitalOcean** - DNS management
- **AWS** - Secrets (Parameter Store for External Secrets)

### Modules
- `global/dns` - All DNS records
- `projects` - Project-specific infrastructure

### Main Terraform Files
- `main.tf` - Core infrastructure (servers, networks, backend config)
- `firewall.tf` - Hetzner Cloud Firewalls for all servers
- `iam.tf` - IAM roles and policies
- `outputs.tf` - Terraform outputs
- `variables.tf` - Input variables
- `bootstrap/` - Bootstrap configuration for S3 backend
  - Creates S3 bucket and DynamoDB table
  - Uses local state
  - See `bootstrap/README.md`

### State Management

**Remote State (S3):**
- Stored in: `s3://jakob-terraform-state/infra/terraform.tfstate`
- Region: eu-central-1
- Locking: DynamoDB table `terraform-state-lock`
- Encryption: Enabled (AES256)
- Versioning: Enabled (for rollback)

**Bootstrap Infrastructure:**
The S3 backend itself is managed by Terraform in `terraform/bootstrap/`:
- Uses local state (`terraform/bootstrap/terraform.tfstate`)
- Creates S3 bucket and DynamoDB table
- Separate from main infrastructure
- See `terraform/bootstrap/README.md` for details

**Do not commit local state files** - they're in `.gitignore`.

### CI/CD Workflow

**Automated via GitHub Actions:**

**On Pull Request:**
1. Run `terraform fmt -check`
2. Run `terraform init`
3. Run `terraform validate`
4. Run `terraform plan`
5. Post plan as PR comment

**On Merge to Main:**
1. Run `terraform init`
2. Run `terraform apply -auto-approve`
3. Infrastructure changes applied automatically

**Manual Operations (for urgent changes):**
```bash
cd terraform
terraform init
terraform plan
terraform apply
```

### Terraform Commands for Local Execution

**AI AGENTS: Provide these commands to the user. NEVER run them yourself.**

When the pipeline cannot complete an operation due to IAM restrictions, use these targeted commands:

#### Adding New SSM Parameter Namespace

When creating an SSM parameter with a NEW path prefix (not in `locals.tf` `app_patterns`):

**Prerequisites:**
1. Add the new app to `locals.tf` in the `app_patterns` map
2. Add the SSM parameter resource to appropriate `_ssm.tf` file

**Step 1 - Update IAM permissions (REQUIRED - run locally with admin AWS credentials):**
```bash
cd /home/jakob/documents/code/infra/terraform

# Update CI role policy (allows pipeline to manage params in new path)
terraform apply -target=aws_iam_role_policy.terraform_ci_policy

# Update External Secrets Operator policy (allows ESO to read params)
terraform apply -target=aws_iam_user_policy.external_secrets_ssm
```

**Step 2 - Pipeline handles parameter creation:**
After IAM policies are updated, the CI pipeline can create parameters in the new path automatically on merge to main.

**Step 3 - Set the actual parameter value:**
After the pipeline creates the parameter with "dummy" value:
- Open AWS Console → Systems Manager → Parameter Store
- Find your new parameter
- Click "Edit" and set the real secret value

#### Other IAM-Restricted Operations

```bash
# Update CI role policy (allows CI to access new SSM paths)
cd /home/jakob/documents/code/infra/terraform
terraform apply -target=aws_iam_role_policy.ci-policy

# Update Terraform CI role
cd /home/jakob/documents/code/infra/terraform
terraform apply -target=aws_iam_role.terraform_ci_role

# Update Terraform CI policy (allows pipeline to manage new SSM paths)
cd /home/jakob/documents/code/infra/terraform
terraform apply -target=aws_iam_role_policy.terraform_ci_policy

# Update External Secrets Operator policy
cd /home/jakob/documents/code/infra/terraform
terraform apply -target=aws_iam_user_policy.external_secrets_ssm
```

### Common Workflows

**Make Infrastructure Changes (PR-based):**
```bash
# 0. ALWAYS start from latest main
git checkout main
git pull origin main

# 1. Create branch from main
git checkout -b feat/bd-XXX-description

# 2. Edit Terraform files
cd terraform
vim main.tf  # or firewall.tf, etc.

# 3. Commit and push
git add .
git commit -m "feat: Description [bd-XXX]"
git push -u origin feat/bd-XXX-description

# 4. Create PR
gh pr create --title "feat: Description [bd-XXX]"

# 5. Review terraform plan in PR comments
# 6. Merge PR → terraform apply runs automatically
```

**Update DNS records:**
```bash
cd terraform/global/dns
# Edit dns.tf
# Follow PR workflow above
```

**Setup CI/CD (One-Time):**
See `terraform/CICD_SETUP.md` for complete guide

**Migrate Service from Docker to Kubernetes (with DNS update):**
```bash
# 1. Deploy application to k8s (via app-of-apps repo)
# 2. Wait for k8s ingress-nginx LoadBalancer to get IP
kubectl get svc -n ingress-nginx ingress-nginx-controller

# Example output:
# NAME                       TYPE           EXTERNAL-IP
# ingress-nginx-controller   LoadBalancer   49.13.123.45

# 3. Update terraform variable with the LoadBalancer IP
cd terraform
# Add to terraform.tfvars:
# k8s_load_balancer_ipv4 = "49.13.123.45"

# 4. Update DNS records to point to k8s
cd terraform/global/dns
# Edit relevant domain file (e.g., schluesselmomente-freiburg.de.tf)
# Change: value = var.hetzner_cloud_server_1_ipv4
# To:     value = var.k8s_load_balancer_ipv4

# 5. Apply via PR workflow
git checkout -b feat/dns-migrate-to-k8s
git add .
git commit -m "feat: Migrate DNS to k8s load balancer"
git push
gh pr create

# 6. Merge PR → DNS updates automatically
# 7. Wait for DNS propagation (usually 5-30 minutes)
# 8. Verify new DNS resolves to k8s LB IP:
dig admin.schluesselmomente-freiburg.de +short

# 9. Test service is accessible via k8s
curl -I https://admin.schluesselmomente-freiburg.de

# 10. Once verified, remove old Docker containers (via infra cleanup PR)
```

**Update firewall rules:**
```bash
cd terraform
# Edit firewall.tf
terraform plan
terraform apply
```

## 🤖 Ansible Patterns

### Inventory
Generated dynamically by Terraform (`inventory.ini.tfpl`).

Groups:
- `k3s_masters` - All 3 k8s nodes (HA setup)
- `k3s_master_init` - First node (bootstrap node)

### Playbooks

**`kube_setup.yml`** - Provision k3s HA cluster
```bash
ansible-playbook -i inventory.ini ansible/playbooks/kube_setup.yml
```

**`argocd_bootstrap.yml`** - Install ArgoCD
```bash
export KUBECONFIG=~/.kube/hetzner-k3s.yaml
ansible-playbook ansible/playbooks/argocd_bootstrap.yml
```

**`server_setup.yaml`** - Initial server configuration

**`kube-cleanup.yml`** - Teardown cluster

### Roles

**`k3s-ha`** - High-availability k3s cluster setup
- First node: initializes cluster
- Additional nodes: join cluster
- Uses k3s native HA (embedded etcd)

**`nginx`** - Nginx configuration (if needed)

## 🐳 Legacy Docker Reverse Proxy

Located in `reverse_proxy/`. Runs on `ubuntu-4gb-nbg1-1`.

### Current Setup
- nginx reverse proxy (port 443)
- Separate certbot container for Let's Encrypt
- Manual cert renewal via cron

### Managed Services
- Schlüsselmomente (frontend + CMS + backend)
- Mimi's Kreativstudio (Ghost CMS)
- Other legacy apps

### Migration Plan
These services are being migrated to the k8s cluster. Once complete, this reverse proxy will be decommissioned.

## 🚀 Complete Setup Flow

From zero to production:

1. **Provision infrastructure:**
   ```bash
   cd terraform
   terraform apply
   ```

2. **Configure servers:**
   ```bash
   ansible-playbook -i inventory.ini ansible/playbooks/server_setup.yaml
   ```

3. **Install k3s cluster:**
   ```bash
   ansible-playbook -i inventory.ini ansible/playbooks/kube_setup.yml
   ```

4. **Bootstrap ArgoCD:**
   ```bash
   export KUBECONFIG=~/.kube/hetzner-k3s.yaml
   ansible-playbook ansible/playbooks/argocd_bootstrap.yml
   ```

5. **Deploy app-of-apps:**
   ```bash
   kubectl apply -f <path-to-app-of-apps-repo>/app-of-apps.yml
   ```

6. **Watch the magic:**
   ArgoCD syncs and deploys all applications automatically.

## 🔐 Secrets Management

- **Terraform variables:** Stored in `terraform.tfvars` (not committed)
- **Kubernetes secrets:** Managed via External Secrets Operator (syncs from AWS Parameter Store)
- **Manual secrets:** Created directly in cluster (e.g., AWS credentials for External Secrets)

## ⚙️ Current State & TODOs

### Active Components
- ✅ K3s cluster (3 nodes, HA)
- ✅ ArgoCD GitOps
- ✅ Hetzner Cloud CCM (load balancers)
- ✅ cert-manager (Let's Encrypt)
- ✅ External Secrets Operator
- ✅ nginx ingress controller

### Planned Improvements
- [x] Move Terraform state to remote backend (S3 + DynamoDB)
- [x] Add monitoring (Rwatch + uptime kuma)
- [ ] Add backup solution for PVCs

## 🛠️ Working with this Repo

### Adding a new server
1. Add resource in `terraform/main.tf`
2. **User runs:** `terraform apply`
3. Update ansible inventory
4. Configure with appropriate playbook

### Updating k3s
1. SSH to nodes
2. Update k3s binary
3. Restart service (rolling update across nodes)

### Disaster Recovery
1. Terraform can reprovision servers
2. Ansible can reconfigure them
3. ArgoCD can redeploy all apps
4. **Critical:** Ensure PVC data is backed up separately

## 📚 Related Repositories

- **app-of-apps** - ArgoCD application definitions
- Individual application repos (blog, immoly, etc.)

## 🔍 Debugging

**Check Terraform state:**
```bash
terraform show
```

**Verify ansible connectivity:**
```bash
ansible all -i inventory.ini -m ping
```

**Get k3s cluster info:**
```bash
export KUBECONFIG=~/.kube/hetzner-k3s.yaml
kubectl cluster-info
kubectl get nodes
```

**Check ArgoCD status:**
```bash
kubectl get applications -n argocd
```

---

**Remember:** This infra repo is the foundation. The app-of-apps repo defines what runs on it.

<!-- BEGIN BEADS INTEGRATION -->
## Issue Tracking with bd (beads)

**IMPORTANT**: This project uses **bd (beads)** for ALL issue tracking. Do NOT use markdown TODOs, task lists, or other tracking methods.

### Why bd?

- Dependency-aware: Track blockers and relationships between issues
- Git-friendly: Dolt-powered version control with native sync
- Agent-optimized: JSON output, ready work detection, discovered-from links
- Prevents duplicate tracking systems and confusion

### Quick Start

**Check for ready work:**

```bash
bd ready --json
```

**Create new issues:**

```bash
bd create "Issue title" --description="Detailed context" -t bug|feature|task -p 0-4 --json
bd create "Issue title" --description="What this issue is about" -p 1 --deps discovered-from:bd-123 --json
```

**Claim and update:**

```bash
bd update <id> --claim --json
bd update bd-42 --priority 1 --json
```

**Complete work:**

```bash
bd close bd-42 --reason "Completed" --json
```

### Issue Types

- `bug` - Something broken
- `feature` - New functionality
- `task` - Work item (tests, docs, refactoring)
- `epic` - Large feature with subtasks
- `chore` - Maintenance (dependencies, tooling)

### Priorities

- `0` - Critical (security, data loss, broken builds)
- `1` - High (major features, important bugs)
- `2` - Medium (default, nice-to-have)
- `3` - Low (polish, optimization)
- `4` - Backlog (future ideas)

### Workflow for AI Agents

**Terraform Policy - ABSOLUTE RULES:**
- ❌ **NEVER** run `terraform init`, `plan`, `apply`, or `destroy`
- ❌ **NEVER** suggest running untargeted `terraform apply`
- ✅ **DO** provide specific `-target=` commands for the user
- ✅ **DO** wait for user to execute and confirm success
- ✅ **DO** verify the user ran the commands before proceeding

**Standard Workflow:**
1. **Start fresh**: `git checkout main && git pull origin main`
2. **Check ready work**: `bd ready` shows unblocked issues
3. **Claim your task atomically**: `bd update <id> --claim`
4. **Create branch**: `git checkout -b feat/bd-XXX-short-description`
5. **Work on it**: Implement, test, document
6. **Discover new work?** Create linked issue:
   - `bd create "Found bug" --description="Details about what was found" -p 1 --deps discovered-from:<parent-id>`
7. **Complete**: `bd close <id> --reason "Done"`

### Auto-Sync

bd automatically syncs via Dolt:

- Each write auto-commits to Dolt history
- Use `bd dolt push`/`bd dolt pull` for remote sync
- No manual export/import needed!

### Important Rules

- ✅ Use bd for ALL task tracking
- ✅ Always use `--json` flag for programmatic use
- ✅ Link discovered work with `discovered-from` dependencies
- ✅ Check `bd ready` before asking "what should I work on?"
- ❌ Do NOT create markdown TODO lists
- ❌ Do NOT use external issue trackers
- ❌ Do NOT duplicate tracking systems

For more details, see README.md and docs/QUICKSTART.md.

## Landing the Plane (Session Completion)

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   bd dolt push
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds

<!-- END BEADS INTEGRATION -->
