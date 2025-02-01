# RKEasy Wiki

Welcome to the official **RKEasy** Wiki! RKEasy is an Ansible-based tool designed to help you deploy, manage, and scale **RKE2 Kubernetes clusters** easily and efficiently.

---

## 🌍 **Table of Contents**

1. [🚀 Introduction](#-introduction)
2. [📂 Project Structure](#-project-structure)
3. [🔧 Prerequisites](#-prerequisites)
4. [📝 Installation & Getting Started](#-installation--getting-started)
5. [🔄 Cluster Management](#-cluster-management)
6. [🔄 Updates & Scaling](#-updates--scaling)
7. [🔐 Security Practices](#-security-practices)
8. [🌐 Add-ons & Extensions](#-add-ons--extensions)
9. [🌐 Semantic Release & Automation](#-semantic-release--automation)
10. [🎓 FAQ & Troubleshooting](#-faq--troubleshooting)

---

## 🚀 Introduction

**RKEasy** is designed to simplify the process of deploying **RKE2** Kubernetes clusters. It targets users looking for a reliable, automated, and extensible solution for managing Kubernetes clusters. With RKEasy, you can:

- **Automatically deploy** Kubernetes clusters.
- **Update**, **scale**, and **remove** clusters.
- Integrate various **add-ons** like **Longhorn**, **Rook/Ceph**, or **Ingress Controllers**.
---

## 📂 **Project Structure**

The directory structure of RKEasy is designed to be modular and easily extendable:

```
RKEasy/
├── ansible.cfg
├── galaxy.yml
├── inventory/
│   └── hosts.yml
├── group_vars/
│   ├── all.yml
│   ├── control_planes.yml
│   └── workers.yml
├── roles/
│   ├── rke2/
│   │   ├── tasks/
│   │   │   ├── install.yml
│   │   │   ├── update.yml
│   │   │   ├── reset.yml
│   │   │   └── scale.yml
│   ├── networking/
│   └── addons/
├── playbooks/
│   ├── install_cluster.yml
│   ├── update_cluster.yml
│   ├── scale_cluster.yml
│   └── remove_cluster.yml
├── .github/
│   └── workflows/
│       └── release.yml
├── .releaserc.yml
├── CHANGELOG.md
└── README.md
```

---

## 🔧 **Prerequisites**

1. **Operating Systems**:
   - Ubuntu 20.04+ / Debian 10+
   - CentOS 8+ / Rocky Linux / AlmaLinux

2. **Software Requirements**:
   - **Ansible** ≥ 2.9
   - **Python** ≥ 3.6
   - **OpenSSH**

3. **Resource Requirements** (Minimum):
   - 2 CPUs, 4GB RAM per node
   - 20GB free disk space

4. **Access Requirements**:
   - SSH access with root privileges or ‘sudo’ permissions

---

## 📝 **Installation & Getting Started**

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/LucEast/RKEasy.git
   cd RKEasy
   ```

2. **Install Dependencies**:
   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

3. **Configure Inventory**:
   Edit the **`inventory/hosts.yml`** file:
   
   ```yaml
   all:
     hosts:
       node1:
         ansible_host: 192.168.1.10
         ansible_user: root
         ansible_ssh_private_key_file: ~/.ssh/id_rsa
       node2:
         ansible_host: 192.168.1.11
         ansible_user: root
         ansible_ssh_private_key_file: ~/.ssh/id_rsa
     children:
       control_planes:
         hosts:
           node1:
       workers:
         hosts:
           node2:
   ```

4. **Install the Cluster**:
   ```bash
   ansible-playbook playbooks/install_cluster.yml -i inventory/hosts.yml
   ```

---

## 🔄 **Cluster Management**

- **Remove Cluster**:
  ```bash
  ansible-playbook playbooks/remove_cluster.yml -i inventory/hosts.yml
  ```

- **Add New Nodes**:
  Update the **`hosts.yml`** file and run:
  ```bash
  ansible-playbook playbooks/scale_cluster.yml -i inventory/hosts.yml
  ```

---

## 🔄 **Updates & Scaling**

1. **Update the Cluster**:
   ```bash
   ansible-playbook playbooks/update_cluster.yml -i inventory/hosts.yml
   ```

2. **Automated Rolling Updates**:
   The playbooks support zero-downtime updates by updating nodes one at a time.

---

## 🔐 **Security Practices**

- **RBAC** is configured by default to control access.
- **TLS** for all cluster communication.
- Support for **PodSecurityPolicies (PSP)** or **PodSecurityAdmission (PSA)** from Kubernetes v1.25.

---

## 🌐 **Add-ons & Extensions**

RKEasy offers predefined roles to integrate popular add-ons:

1. **Longhorn (Distributed Storage)**:
   ```bash
   ansible-playbook playbooks/addons.yml -e "addon=longhorn"
   ```

2. **Rook/Ceph (Storage Solution)**:
   ```bash
   ansible-playbook playbooks/addons.yml -e "addon=rook"
   ```

3. **Ingress Controller (NGINX)**:
   ```bash
   ansible-playbook playbooks/addons.yml -e "addon=nginx"
   ```

---

## 🌐 **Semantic Release & Automation**

RKEasy uses **Semantic Release** for automated versioning and GitHub releases.

1. **Release Workflow** (via GitHub Actions):
   
   **`.github/workflows/release.yml`:**
   ```yaml
   name: Semantic Release

   on:
     push:
       branches:
         - main

   jobs:
     release:
       runs-on: ubuntu-latest

       steps:
         - name: Checkout Repository
           uses: actions/checkout@v4

         - name: Setup Node.js
           uses: actions/setup-node@v4
           with:
             node-version: '20'

         - name: Install Dependencies
           run: npm install

         - name: Run Semantic Release
           env:
             GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
           run: npx semantic-release
   ```

2. **Conventional Commit Examples**:
   - `feat: add dynamic node scaling`
   - `fix: correct token retrieval`
   - `chore: update dependencies`

---

## 🎓 **FAQ & Troubleshooting**

1. **Error: `No set of running pods found to reclaim resources`**
   - **Solution**: Check memory requirements and adjust pod resource limits.

2. **SSH Issues with Ansible**
   - **Solution**: Ensure the correct SSH key is specified in `inventory/hosts.yml`.

3. **Cluster Stuck in Pending State**
   - **Solution**: Verify network configuration and ensure CNI plugins are correctly installed.

---

Thank you for using RKEasy! 🚀 If you have questions or encounter issues, feel free to create an issue on [GitHub](https://github.com/LucEast/RKEasy/issues) or contribute to the documentation.

Happy Clustering! 🚀🌐

