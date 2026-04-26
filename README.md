# Ansible Beginner Playbooks

A small starter repository for learning Ansible fundamentals with simple, practical playbooks.

## What this repo includes

- **Connectivity check**: `playbooks/ping_servers.yml`
- **Package + service management**: `playbooks/install_apache.yml`
- **User management**: `playbooks/create_user.yml`
- **Inventory example**: `inventory/hosts.ini`

## Repository structure

```text
.
├── inventory/
│   └── hosts.ini
├── playbooks/
│   ├── create_user.yml
│   ├── install_apache.yml
│   └── ping_servers.yml
└── README.md
```

## Prerequisites

- Ansible installed on your control machine
- SSH access to target hosts
- A Linux environment on target hosts
- `sudo`/privileged access for playbooks that use `become: true`

## Configure inventory

Edit `inventory/hosts.ini` and replace the example IP addresses with your own hosts.

Example:

```ini
[web]
10.0.0.21
10.0.0.22
```

## Run the playbooks

From the repository root:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/ping_servers.yml
ansible-playbook -i inventory/hosts.ini playbooks/install_apache.yml
ansible-playbook -i inventory/hosts.ini playbooks/create_user.yml
```

## What each playbook does

1. **`ping_servers.yml`**
   - Runs Ansible `ping` against all hosts in inventory.

2. **`install_apache.yml`**
   - Targets the `web` group.
   - Installs Apache (`httpd`) using `yum`.
   - Starts the Apache service.

3. **`create_user.yml`**
   - Runs on all hosts.
   - Creates a local user named `ansible_user`.

## Notes

- `install_apache.yml` is currently written for yum-based systems (e.g., RHEL/CentOS).
- If your hosts use Debian/Ubuntu, switch the package/service names and module usage accordingly.

---

Happy learning with Ansible 🚀
