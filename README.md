# 🚀 OpenStack VM Provisioning via Ansible & Cloud-init

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![OpenStack](https://img.shields.io/badge/Openstack-ED1944?style=for-the-badge&logo=openstack&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white)

## 📌 Project Context & Overview

This repository contains a Proof of Concept (PoC) demonstrating the automated deployment and configuration of an Ubuntu Virtual Machine on an OpenStack infrastructure.

**Context:** This lab was originally developed as part of my technical upskilling during my Cloud & Network Architecture apprenticeship at **Orange Innovation**. The primary objective was to move away from manual GUI deployments (via the OpenStack Dashboard [image_agent_tag_17255150813177457068]) and implement a robust **Infrastructure as Code (IaC)** approach.

> 🛡️ **DevSecOps / Sanitization Notice:**
> *Please note that all code, scripts, and configurations presented in this repository have been thoroughly sanitized and abstracted. All internal IP addresses, proprietary network configurations, proxy settings, credentials, and company-specific variables have been removed or replaced with generic placeholders. This repository serves strictly as a personal educational portfolio piece and does not expose any internal infrastructure from my employer.*

## ⚙️ Architecture & Automation Flow

The automation workflow relies on three core components:

1. **OpenStack Authentication (`openrc.sh`):**
   A script to load the necessary environment variables, allowing the local terminal to authenticate against the OpenStack Identity API (Keystone).
2. **Infrastructure Deployment (`create_vm.yml`):**
   The main Ansible playbook. It uses the `openstack.cloud.server` module to provision the VM based on specific parameters (Flavor: `m1.large`, Image: `ubuntu-cloud-2204`). [image_agent_tag_17255150813177455547]
3. **OS Bootstrapping (`cloud-config.yaml`):**
   A Cloud-init userdata payload injected during the VM boot sequence. It is responsible for:
   - Creating a default user with sudo privileges.
   - Injecting authentication methods (abstracted in this public version).
   - Installing essential packages: `python3`, `docker-ce`, `openstackclient`.
   - Downloading and installing `kubectl` for future Kubernetes node preparation.

## 📂 Repository Structure

- `create_vm.yml`: The main Ansible playbook for VM deployment.
- `cloud-config.yaml`: The userdata script for post-provisioning OS configuration.
- `openrc.sh`: Template file for OpenStack environment variables.

## 🚀 Usage

**1. Clone the repository:**
```bash
git clone [https://github.com/YOUR_GITHUB_USERNAME/openstack-ansible-provisioning.git](https://github.com/YOUR_GITHUB_USERNAME/openstack-ansible-provisioning.git)
cd openstack-ansible-provisioning
