# Local Cloud DevOps Homelab

A personal **local cloud environment** built to practice DevOps fundamentals
using Linux virtualization, infrastructure automation, and container platforms.

This homelab is intentionally designed to be:
- Easy to break
- Easy to rebuild
- Close to real production systems

---

## 🎯 Project Goals

The goal of this homelab is to simulate a **small-scale cloud environment**
on a local machine in order to:

- Learn Linux system administration
- Understand virtualization and networking
- Practice DevOps tools and workflows
- Experiment safely with failures and recovery
- Build production-like infrastructure without cloud costs

---

## ☁️ What "Local Cloud" Means Here

This project treats a laptop as a **mini cloud provider**:

- The host OS acts as the hypervisor
- Virtual machines behave like cloud instances
- Networking mimics private cloud networking (NAT, bridges)
- Services are deployed, monitored, broken, and fixed

The focus is not performance, but **realism and reproducibility**.

---

## 🧱 High-Level Architecture

- **Host OS**: Ubuntu Desktop (Linux workstation + hypervisor)
- **Virtualization**: KVM + libvirt
- **VM Management**: virt-manager
- **Guest OS**: Ubuntu Server (minimal images)
- **Access**: SSH-based, no GUI in servers

Each VM is treated as a disposable cloud instance.

---

## 🧪 Lab Philosophy

This lab follows these principles:

- **Infrastructure is disposable**
- **Everything should be reproducible**
- **Break things on purpose**
- **Fix them using documentation and automation**
- **Prefer realism over shortcuts**

Mistakes are expected and encouraged.

---

## 🛠️ Tools & Technologies (evolving)

Planned and implemented tools include:

- Linux (Ubuntu Server)
- KVM / libvirt
- SSH
- Docker & containerization
- Docker Compose
- Ansible
- CI/CD pipelines
- Kubernetes (k3s)
- Monitoring & logging tools

---

## 🗺️ Project Roadmap

- [x] Linux host setup
- [x] KVM & virtualization
- [x] First server VM
- [ ] Secure remote access (SSH keys)
- [ ] Container platform (Docker)
- [ ] Service deployment
- [ ] Automation (Ansible)
- [ ] Multi-node cluster
- [ ] Kubernetes (k3s)
- [ ] Observability & failure scenarios

---
