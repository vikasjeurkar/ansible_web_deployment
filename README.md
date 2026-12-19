# Ansible Automated Web Server Deployment on AWS EC2

## Project Overview

This project demonstrates automated web server deployment using Ansible. An Ubuntu Desktop system acts as the Ansible Control Node, while two AWS EC2 Ubuntu instances act as Managed Nodes.

Ansible connects to both managed nodes using SSH key-based authentication, installs and configures Apache2, and deploys a custom HTML webpage automatically.

The deployed webpage displays:

**VIKAS JEURAKR**

## Architecture

```text
             Ubuntu Desktop
            Ansible Control Node
                     |
                 SSH (Port 22)
                     |
          -------------------------
          |                       |
      AWS EC2-01              AWS EC2-02
      Managed Node 1          Managed Node 2
      Ubuntu 24.04            Ubuntu 24.04
          |                       |
       Apache2                 Apache2
          |                       |
       HTTP :80                HTTP :80
          |                       |
      Web Browser             Web Browser
          |                       |
    VIKAS JEURAKR          VIKAS JEURAKR
```

## Technologies Used

- Ubuntu Desktop – Ansible Control Node
- Ansible – Configuration Management and Automation
- AWS EC2 – Managed Nodes
- Ubuntu 24.04 LTS – Operating System
- Apache2 – HTTP Web Server
- SSH – Secure Remote Connectivity
- YAML – Ansible Playbook Configuration
- HTML – Custom Webpage

## Infrastructure Configuration

| Component | Configuration |
|---|---|
| Control Node | Ubuntu Desktop |
| Managed Nodes | 2 AWS EC2 Instances |
| Operating System | Ubuntu 24.04 LTS |
| Automation Tool | Ansible |
| Web Server | Apache2 |
| SSH Port | 22 |
| HTTP Port | 80 |
| Authentication | SSH Private Key |

## Project Directory Structure

```text
ansible-web-project/
│
├── inventory
├── install-webserver.yml
├── index.html
└── README.md
```

## Implementation

### 1. Prepare Ubuntu Desktop Control Node

Update the system:

```bash
sudo apt update
sudo apt upgrade -y
```

Install Ansible and SSH client:

```bash
sudo apt install ansible openssh-client -y
```

Verify Ansible:

```bash
ansible --version
```

### 2. Configure SSH Key-Based Authentication

Configure the AWS EC2 private key on Ubuntu Desktop:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/ansible-key.pem
```

Test SSH connectivity to both EC2 instances.

### 3. Configure Ansible Inventory

Create an inventory file containing both managed nodes.

### 4. Verify Connectivity

```bash
ansible -i inventory webservers -m ping
```

### 5. Execute the Ansible Playbook

```bash
ansible-playbook -i inventory install-webserver.yml
```

### 6. Verify Web Server Deployment

Access both EC2 instances through their public IP addresses:

```text
http://EC2_1_PUBLIC_IP
http://EC2_2_PUBLIC_IP
```

Expected output:

**VIKAS JEURAKR**

Successfully Deployed Using Ansible

## Skills Demonstrated

- Linux System Administration
- AWS EC2 Management
- Ansible Configuration Management
- SSH Authentication
- Inventory Management
- YAML Playbook Development
- Apache2 Installation and Configuration
- Automated Web Server Deployment

## Author

**Vikas Jeurkar**

Linux System Administrator | AWS Cloud Support Engineer | Ansible Automation

GitHub: https://github.com/vikasjeurkar
