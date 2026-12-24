# 💻 Operating Systems

This page documents the operating systems and virtual machines
included in the Security Home-Lab.

Each system has a specific purpose within the project. This inventory
will grow as the lab develops.

---

## 📋 Systems Overview

| Operating System | VM Name | RAM | CPU |
|---|---|---|---|
| Windows Server 2008 | Windows Server | 4 GB | 2 |
| Kali Linux | Kali Linux | 4 GB | 2 |
| Linux | Metasploitable 2 | 2 GB | — |
| Ubuntu | SnortVM | 8 GB | 4 |
| pfSense / FreeBSD | pfSense | 4 GB | 2 |
| Ubuntu | Wazuh | 8 GB | 4 |

---

## ![Windows Server 2008](https://upload.wikimedia.org/wikipedia/commons/0/01/2008_Windows_Server_logo.svg) Windows Server 2008
**Category** · Server Operating System

Windows Server 2008 is a Microsoft server operating system.
It is included in the lab as a legacy Windows environment.

| Property | Details |
|---|---|
| Architecture | 64-bit |
| RAM | 4 GB |
| Processors | 2 |
| Virtual Disk | 60 GB |
| Status | Present in lab |

**Purpose in the Lab**

- Provide a legacy Windows environment.
- Support future Windows focused learning projects.

---

## ![Kali Linux](https://cdn.simpleicons.org/kalilinux/557C94?size=32) Kali Linux

**Category** · Linux Workstation

Kali Linux is a Linux distribution designed for security related
work and technical learning.

| Property | Details |
|---|---|
| Architecture | 64-bit |
| RAM | 4 GB |
| Processors | 2 |
| Virtual Disk | 80.09 GB |
| Status | Present in lab |

**Purpose in the Lab**

- Serve as the primary security learning workstation.
- Support the Red Team learning track.

---

## ![Linux](https://cdn.simpleicons.org/linux/FCC624?size=32) Metasploitable 2

**Category** · Linux Lab System

Metasploitable 2 is a deliberately vulnerable virtual machine
created for security education.

| Property | Details |
|---|---|
| Operating System | Linux |
| RAM | 2 GB |
| Processors | To be recorded |
| Virtual Disk | 8 GB |
| Status | Present in lab |

**Purpose in the Lab**

- Provide a dedicated practice environment.
- Support future controlled learning scenarios.

---

## ![Ubuntu](https://cdn.simpleicons.org/ubuntu/E95420?size=32) Ubuntu Server

**Category** · Linux Server

Ubuntu Server provides the Linux server environment used
for the Snort VM.

| Property | Details |
|---|---|
| VM Name | SnortVM |
| Architecture | 64-bit |
| RAM | 8 GB |
| Processors | 4 |
| Virtual Disk | 60 GB |
| Installer ISO | Ubuntu Server 24.04.3 |
| Installed Version | To be confirmed |

**Purpose in the Lab**

- Host the standalone Snort environment.
- Support network monitoring documentation.

---

## ![FreeBSD](https://cdn.simpleicons.org/freebsd/AB2B28?size=32) pfSense

**Category** · Firewall Platform

pfSense is a firewall and networking platform based on FreeBSD.
It is included as the firewall component of the lab.

| Property | Details |
|---|---|
| Platform | pfSense |
| Base System | FreeBSD |
| Architecture | 64-bit |
| RAM | 4 GB |
| Processors | 2 |
| Virtual Disk | 25 GB |
| Status | Present in lab |

**Purpose in the Lab**

- Provide the lab firewall.
- Support the separate pfSense and Snort setup.

---

## ![Ubuntu](https://cdn.simpleicons.org/ubuntu/E95420?size=32) Ubuntu — Wazuh VM

**Category** · Linux Server

This virtual machine is intended for the Wazuh learning
portion of the project.

| Property | Details |
|---|---|
| VM Name | wazuh |
| Architecture | 64-bit |
| RAM | 8 GB |
| Processors | 4 |
| Virtual Disk | 60 GB |
| Installed Version | To be confirmed |

**Purpose in the Lab**

- Provide a dedicated environment for Wazuh.
- Support future monitoring documentation.

**Progress**

VM created. Further work is planned.

---

## 📌 Documentation Notes

- Hardware values reflect the VirtualBox settings recorded
  during the initial lab setup.
- Installed operating system versions will be recorded
  once confirmed.
- This inventory will be updated as the project grows.

---

[← Back to Security Home-Lab](README.md)
