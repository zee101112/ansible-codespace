# ansible-codespace

This project provides an Ansible development environment using a dev container on Ubuntu 24.04.2 LTS.

## Project Structure

```
inventory.ini
playbooks/
    hello.yml
ansible-venv/
    (Python virtual environment with Ansible and collections)
```

## Getting Started

1. **Open the Dev Container**  
   Open this repository in VS Code and reopen in the dev container when prompted.

2. **Activate the Python Virtual Environment**  
   Run:
   ```sh
   source ansible-venv/bin/activate
   ```

3. **Run a Playbook**  
   Example:
   ```sh
   ansible-playbook -i inventory.ini playbooks/hello.yml
   ```

## Directory Overview

- `inventory.ini`: Ansible inventory file.
- `playbooks/`: Directory for Ansible playbooks.
- `ansible-venv/`: Python virtual environment with Ansible and required collections.

## Requirements

- Docker (for dev containers)
- Visual Studio Code with Remote - Containers extension

## References

- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Galaxy](https://galaxy.ansible.com/)

---

Feel free to customize this README for your specific project