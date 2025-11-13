This project demonstrates a role-based Ansible setup to install and configure an Apache webserver and deploy a simple `index.html`.


## Features
- Role-based structure (`roles/webserver`)
- Idempotent tasks and handlers
- Example `ansible.cfg` and inventory
- GitHub Action to run `ansible-lint` on pushes and PRs
- Optional Molecule setup for role testing


## Requirements
- Control node (your laptop) with:
- Ansible 2.14+ or ansible-core 2.14+ (recommended)
- Python 3.8+
- ansible-lint (for linting)
- molecule & docker (if you run molecule tests)


- Managed node(s): any Debian/Ubuntu-based VM for the example. Provide SSH access and a user with sudo privileges.


## Quick start
1. Clone the repo:
```bash
git clone https://github.com/<your-username>/Automation-using-Ansible.git
cd Automation-using-Ansible
