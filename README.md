# Automated LEMP Stack and WordPress Deployment with Ansible

## Project Overview

This project automates the deployment and configuration of a WordPress website on an Ubuntu Server using Ansible.

Instead of manually installing and configuring each component, Ansible playbooks and reusable roles manage the deployment in a repeatable way. The project is designed as a hands-on infrastructure automation exercise and demonstrates how configuration management can simplify server provisioning.

## Objectives

- Automate the installation and configuration of the LEMP stack.
- Deploy and configure WordPress on an Ubuntu Server.
- Organize automation into reusable Ansible roles.
- Use variables and templates to keep configuration maintainable.
- Use handlers to restart or reload services when configuration changes.
- Protect sensitive variables with Ansible Vault.
- Use tags to run selected parts of the automation.
- Add validation and error handling to improve playbook reliability.
- Verify repeatable execution through Ansible idempotency.

## Technologies Used

- **Ansible** – configuration management and deployment automation
- **Ubuntu Server** – managed host / deployment environment
- **Nginx** – web server
- **MySQL** – relational database
- **PHP-FPM** – PHP application processing
- **WordPress** – content management system
- **YAML** – Ansible playbook and variable configuration
- **Ansible Vault** – encryption of sensitive variables
- **SSH** – secure communication between the control node and managed host

## Architecture

The Ansible control node connects to the Ubuntu managed server over SSH. The main playbook applies the relevant roles to install and configure Nginx, MySQL, PHP-FPM, and WordPress.

```text
                 Ansible Control Node
                         |
                         | SSH
                         v
                 Ubuntu Managed Server
                         |
          +--------------+--------------+
          |              |              |
        Nginx          MySQL          PHP-FPM
          |              |              |
          +--------------+--------------+
                         |
                     WordPress
                         |
                    Web Browser
```

## Example Project Structure

The exact structure may differ depending on how the project was organized. Update this tree to match your repository before publishing.

```text
ansible-lemp-wordpress/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── group_vars/
│   ├── wordpress.yml
│   └── vault.yml
├── roles/
│   ├── nginx/
│   │   ├── tasks/
│   │   ├── handlers/
│   │   ├── templates/
│   │   └── defaults/
│   ├── mysql/
│   │   ├── tasks/
│   │   └── handlers/
│   ├── php/
│   │   └── tasks/
│   └── wordpress/
│       ├── tasks/
│       └── templates/
├── site.yml
├── requirements.yml
└── README.md
```

## Prerequisites

Before running the playbook, prepare:

- An Ansible control node with Ansible installed.
- An Ubuntu Server managed host reachable over SSH.
- SSH key-based authentication configured for the Ansible connection.
- A user with the required `sudo` privileges.
- Network access from the managed host to download required packages and WordPress files.
- The inventory and variables updated for your environment.

Check the Ansible installation:

```bash
ansible --version
```

Check connectivity (replace the inventory path or group name if yours differs):

```bash
ansible -i inventory/hosts.ini wordpress -m ansible.builtin.ping
```

## Configuration

1. Clone the repository:

   ```bash
   git clone <YOUR_REPOSITORY_URL>
   cd <YOUR_REPOSITORY_DIRECTORY>
   ```

2. Update the inventory with the address and SSH connection details of your Ubuntu Server.

3. Review the variables and templates. Set values appropriate for your environment.

4. Create or edit the encrypted Vault file for sensitive values. For example:

   ```bash
   ansible-vault create group_vars/vault.yml
   ```

   Add the variable names expected by your roles and playbook. Keep the Vault password separate from the repository.

5. Check that the main playbook references the correct inventory, variables, and roles.

> **Important:** Do not commit plaintext passwords, private SSH keys, or your Ansible Vault password. An encrypted Vault file may be committed only if its password is stored securely outside the repository.

## Run the Deployment

First, validate the playbook syntax:

```bash
ansible-playbook -i inventory/hosts.ini site.yml --syntax-check
```

Then run the deployment:

```bash
ansible-playbook -i inventory/hosts.ini site.yml --ask-vault-pass
```

If your project uses a different inventory, playbook filename, or host group, replace these example values with the actual names in your repository.

## Useful Ansible Commands

List hosts:

```bash
ansible-inventory -i inventory/hosts.ini --list
```

Test connectivity:

```bash
ansible -i inventory/hosts.ini wordpress -m ansible.builtin.ping
```

List tasks:

```bash
ansible-playbook -i inventory/hosts.ini site.yml --list-tasks
```

List tags:

```bash
ansible-playbook -i inventory/hosts.ini site.yml --list-tags
```

Run a selected tag:

```bash
ansible-playbook -i inventory/hosts.ini site.yml --tags nginx --ask-vault-pass
```

Run syntax validation:

```bash
ansible-playbook -i inventory/hosts.ini site.yml --syntax-check
```

## Ansible Concepts Practiced

- Inventory and host groups
- Playbooks and task execution
- Variables, facts, and templates
- Roles and reusable task organization
- Handlers and notifications
- Tags and selective execution
- Ansible Vault
- Error handling with `ignore_errors`, `failed_when`, `changed_when`, `block`, `rescue`, and `always`
- Validation with the `assert` module
- Idempotent configuration management

## Verification and Testing

After deployment, verify the services on the managed server:

```bash
sudo systemctl status nginx
sudo systemctl status mysql
sudo systemctl status php*-fpm
```

Also verify that:

- The WordPress site loads from a browser using the configured server address or domain.
- WordPress can connect to its database.
- The required services are enabled and running.
- A second playbook run does not make unnecessary changes. Review the `changed` count and investigate any tasks that report changes on every run.

## Screenshots to Add

Add genuine screenshots from your own environment, such as:

1. Ansible project directory structure.
2. Inventory and role organization (hide private IPs or other sensitive details if needed).
3. Successful Ansible playbook execution.
4. A second playbook run demonstrating idempotency.
5. WordPress website loading in a browser.
6. Service status showing Nginx, MySQL, and PHP-FPM running.
7. Ansible Vault encrypted file header (never show the Vault password or decrypted secrets).

You can place images in a `screenshots/` directory and embed them like this:

```markdown
![Successful Ansible deployment](screenshots/ansible-deployment.png)
```

## Security Notes

- Keep passwords in Ansible Vault rather than plaintext variable files.
- Never publish the Vault password, private keys, tokens, or decrypted secrets.
- Use least-privilege SSH and sudo access where practical.
- Review file permissions for WordPress configuration files.
- Replace example values and credentials before using this project in another environment.

## Learning Outcome

Through this project, I gained practical experience using Ansible to automate server configuration and WordPress deployment. I practiced organizing infrastructure automation into roles, managing configuration with variables and templates, protecting secrets, handling task failures, and validating repeatable deployments.

## Future Improvements

- Add automated tests and CI checks for Ansible syntax and linting.
- Add TLS/HTTPS configuration with a trusted certificate.
- Improve firewall and SSH hardening.
- Add backups for the WordPress files and database.
- Add monitoring and centralized logging.
- Integrate the deployment into a CI/CD pipeline.

---

**Note:** This repository documents a learning project. Review and adapt the configuration, security settings, and variable names for your own environment before using it in production.
