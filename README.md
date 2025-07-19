# Ansible Beginner Playbooks

This repository contains simple Ansible playbooks for beginners.  
These playbooks can be used to learn basic Ansible concepts like:
- Pinging servers
- Installing packages
- Creating users

## Playbooks Included
1. **ping_servers.yml** – Checks connectivity to all servers.
2. **install_apache.yml** – Installs and starts Apache web server.
3. **create_user.yml** – Creates a new user on all servers.

## How to Run
1. Update your `inventory/hosts.ini` with server IPs.
2. Run a playbook:
   ```bash
   ansible-playbook -i inventory/hosts.ini playbooks/ping_servers.yml
   ```

---

Happy learning with Ansible! 🚀
