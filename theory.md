Ansible is an open-source automation tool used for configuration management, application deployment, orchestration, and infrastructure automation.
Ansible uses an agentless, push-based architecture where the control node communicates with managed nodes over SSH or WinRM, executes modules remotely, and enforces desired state using playbooks.
Execution Flow (Very Important)
User runs playbook/ad-hoc command
Inventory resolves target hosts
SSH/WinRM connection established
Required module copied to remote node
Module executed using Python
Output returned to control node
Temporary files cleaned up

inventory is a list of managed nodes(hosts) and groups on which ansible runs playbooks.
type of inventory:
static inventory: manually written file 
dynamic inventory: used when servers are created dynamically(aws, azure, gcp),
pulls hosts from cloud APIs
default inventory location: /etc/ansible/hosts

module - module is a pre-built unit of work that performs a specific task on managed nodes.
Examples:
Install packages
Manage services
Copy files
Create users
Execute commands
In playbooks, tasks call modules.

 Modules Work (Internals – Interview Favorite)
Module is pushed to target node
Executed via Python (or PowerShell on Windows)
Returns JSON output
Ansible removes module after execution


variable - variable is a placeholder for dynamic values in playbooks, tasks, templates, or roles.
Helps reuse values across multiple hosts
Makes playbooks dynamic and environment-independent
inventory variables - defined inside inventory files.

facts - Facts are automatically collected system information from managed nodes.
Includes hardware, OS, network, and environment info.
Collected using the setup module.
Stored as variables, so they can be used in playbooks, templates, or conditionals.

template - template is a file with dynamic content that can be rendered for each host.
Uses Jinja2 templating engine.
Commonly used for configuration files (nginx, Apache, application configs).
You define a file with placeholders, and Ansible fills it dynamically using variables.

A handler is a special task that runs only when notified by another task.
Typically used for restarting/reloading services after a configuration change.
Ensures idempotency: service restarts only if needed.
A normal task runs (like template or copy).
If that task changes something, it sends a notification to a handler.
Handlers run once per play at the end of the play by default.

roles - role is a predefined, reusable, and organized set of tasks, handlers, variables, templates, and files. Helps structure playbooks for large projects.
Makes playbooks modular and maintainable.
Roles allow you to reuse automation code across multiple playbooks/projects.

ansible - Vault is a feature in Ansible to encrypt sensitive data like passwords, keys, or secrets.
Allows you to store secrets in playbooks, vars files, or roles safely.
Ensures security while keeping automation files in version control.

Run playbook with password prompt:
ansible-playbook site.yml --ask-vault-pass
# Create encrypted file
ansible-vault create secrets.yml

# Edit encrypted file
ansible-vault edit secrets.yml

# Use in playbook
ansible-playbook site.yml --ask-vault-pass

# Change vault password
ansible-vault rekey secrets.yml

Ad-hoc Commands - Ad-hoc commands are one-liner commands used to perform quick tasks on managed nodes without writing a playbook.
Useful for immediate tasks, debugging, or testing.
Executed using the ansible CLI, not ansible-playbook.

Basic Syntax
ansible <host-pattern> -m <module> -a "<module-arguments>" [options]

playbook- Ansible playbook is a YAML file that defines a set of tasks to be executed on managed hosts in an automated, repeatable, and idempotent manner.

playbook for installing and starting the nginx service 
---
- name: Install and start NGINX
  hosts: all
  become: yes(It tells Ansible to run tasks with elevated privileges (sudo).)

  tasks:
    - name: Install nginx
      yum:
        name: nginx
        state: present

    - name: Start and enable nginx service
      service:
        name: nginx
        state: started
        enabled: yes
