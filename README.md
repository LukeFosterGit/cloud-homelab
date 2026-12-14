# Cloud Homelab

A virtualized Linux environment for deploying and operating a containerized web application. The project uses Hyper-V, Ubuntu Server, Docker Compose, and Ansible, with a planned Azure deployment managed through Terraform.

The focus is on repeatable infrastructure configuration, network separation, least-privilege access, persistent data, and operational troubleshooting.

## System architecture

```text
Windows host (Hyper-V)
├── ubuntu-server (Ansible controller + original application)
└── Ubuntu managed VMs (test and assessment)
    ├── SSH key authentication / UFW
    ├── Ansible-managed host configuration
    └── Docker Compose network
        ├── Nginx reverse proxy     host TCP/80
        │   └── Flask + Gunicorn    internal TCP/5000
        │       └── PostgreSQL 17   internal TCP/5432
        │           └── Named data volume
        └── Container health checks and restart policies
```

Only Nginx publishes an application port to the Ubuntu host. Flask and PostgreSQL communicate through the Docker network using Compose service names. This is a LAN-only HTTP deployment, not a public-facing production service.

Ansible runs from the controller to configure managed Ubuntu VMs and deploy the application. Initial VM creation, network setup, and SSH access bootstrap are performed separately.

## Implemented components

**Ubuntu and host administration**
- Ubuntu Server VMs running on Hyper-V, accessed using SSH keys.
- Linux permissions, systemd, UFW, package management, and log-based diagnostics.
- SSH hardening with password authentication disabled.
- Host-level Nginx configuration from earlier testing, subsequently disabled to prevent a conflict with the Docker reverse proxy.

**Containerized application**
- Nginx routes HTTP traffic to a Flask application served by Gunicorn.
- PostgreSQL stores application records in a persistent Docker named volume.
- Compose defines service networking, startup dependencies, health checks, restart policies, and resource limits.
- Flask runs as a non-root user with dropped Linux capabilities, read-only root filesystem, restricted privilege escalation, and a writable temporary mount.
- Runtime values are supplied through a local `.env` file excluded from version control; `.env.example` documents the required keys.

**Configuration automation — completed**
- Ansible inventory, host/group variables, reusable roles, and deployment playbooks.
- Automated package installation, directory and permission management, Docker installation, and service configuration.
- SSH configuration management and UFW firewall rules.
- Ansible Vault and Jinja2 templates for securely generating application environment files.
- Automated deployment of the existing Docker Compose application to fresh Ubuntu VMs.
- PostgreSQL database restoration from a backup, with safeguards against restoring over an existing database.
- Verified deployment idempotency, application health, database persistence after reboot, and service recovery using Ansible.

The application has been successfully reproduced and recovered on separate Ubuntu VMs. See the [implementation plan](docs/roadmap.md).

## Run the application locally

Prerequisites: Linux host with Docker Engine and the Docker Compose plugin installed.

```bash
cd app
cp .env.example .env
# Set local credentials in .env before starting.
docker compose config --quiet
docker compose up -d --build
docker compose ps
curl -i http://localhost/health
curl -i http://localhost/messages
```

The application expects the PostgreSQL `messages` table to exist. **Initializing a clean database without a backup is not yet fully automated.** Ansible can restore an existing PostgreSQL backup to a fresh database, including the schema and its records.

Git contains application source and configuration, not database records or plaintext credentials.

A named volume persists database files across normal container recreation. Avoid `docker compose down -v` when that data needs to be preserved.

## Design and operations

| Area | Approach | Current limitation / next step |
|---|---|---|
| Network exposure | Single Nginx entry point; private app and database ports | HTTPS not configured for external access |
| Application runtime | Gunicorn behind Nginx; health checks and restart policies | Basic outage recovery and reboot persistence tested; advanced monitoring planned |
| Data durability | Persistent PostgreSQL volume; logical backup and Ansible-managed restoration | Automated backup scheduling and clean database initialization still needed |
| Container security | Non-root Flask process, reduced privileges and filesystem writes | Image scanning not yet integrated |
| Secret management | Ansible Vault and restricted application environment files | Azure-based secret management planned for cloud deployment |
| Automation | Reusable Ansible playbooks and roles; fresh-VM deployment verified | Initial VM provisioning and SSH bootstrap remain manual |
| Cloud | Azure selected for the next infrastructure environment | Terraform configuration and deployment pending |

## Documentation

- [Implementation plan](docs/roadmap.md)

## Planned Azure architecture

Use Terraform to provision a small Azure resource group, VNet/subnet, network security rules, and Linux VM suitable for the existing Compose application. Configure deployment through Ansible, apply least-privilege Azure RBAC, and add monitoring, budget controls, backup/restore validation, and a teardown procedure.

Azure is **planned**, not deployed. Advanced multi-node orchestration and AWS are outside the current project scope.
