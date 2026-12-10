<!-- Visual redesign pass: presentation assets and layout only. Technical copy and data are preserved. -->

<p align="center">
  <img src="assets/banners/network-hero-3d.svg" alt="Enterprise Defense-in-Depth — 3D network engineering banner" width="100%">
</p>

<p align="center">
  <strong>Corporate Network Infrastructure &amp; Cybersecurity</strong><br>
  <em>Cisco Packet Tracer · Network Security · Infrastructure Design</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-049FD9?style=for-the-badge&amp;logo=cisco&amp;logoColor=white" alt="Cisco Packet Tracer">
  <img src="https://img.shields.io/badge/Focus-Network%20Security-087EBD?style=for-the-badge&amp;logo=kalilinux&amp;logoColor=white" alt="Network Security">
  <img src="https://img.shields.io/badge/Architecture-Defense--in--Depth-123D63?style=for-the-badge" alt="Defense in Depth">
</p>

<p align="center">
  <a href="#-english">🇺🇸 English</a> &nbsp;·&nbsp;
  <a href="#-português">🇧🇷 Português</a>
</p>

<p align="center">
  <sub>NETWORK ENGINEERING&nbsp; / &nbsp;VLAN SEGMENTATION&nbsp; / &nbsp;ROUTING &amp; SWITCHING&nbsp; / &nbsp;INFRASTRUCTURE SECURITY</sub>
</p>

<p align="center">
  <a href="topology/enterprise-network-topology.png">NETWORK TOPOLOGY</a> &nbsp;·&nbsp;
  <a href="topology/enterprise-network.pkt">PACKET TRACER FILE</a> &nbsp;·&nbsp;
  <a href="tests/README.md">TEST EVIDENCE</a> &nbsp;·&nbsp;
  <a href="configs/README.md">CONFIGURATION INDEX</a>
</p>

---

<p align="center">
  <img src="assets/diagrams/section-overview.svg" alt="Project overview technical section header" width="100%">
</p>

## 📌 Project Overview

An enterprise network infrastructure and cybersecurity simulation developed in **Cisco Packet Tracer**.

The project explores the **Defense-in-Depth** security model through network segmentation, controlled inter-VLAN communication, perimeter security, secure administrative access, and centralized authentication.

> **Objective:** Design a segmented corporate network with layered security controls, simulating real-world enterprise infrastructure.

<p align="center">
  <img src="assets/animations/protocol-pulse.svg" alt="Animated network data flow divider" width="100%">
</p>

---

# 🇺🇸 English

<p align="center">
  <img src="assets/diagrams/section-overview.svg" alt="Network engineering architecture section header" width="100%">
</p>

## 🏗️ Network Architecture

<p align="center">
  <img src="assets/diagrams/network-architecture-3d.svg" alt="Isometric enterprise network architecture visualization" width="100%">
</p>

| Component | Role |
|:--|:--|
| **Core Layer — Cisco 3560** | Layer 3 switching, inter-VLAN routing, and centralized access policies |
| **Access Layer — Cisco 2960** | Departmental connectivity and VLAN segmentation |
| **Border Router — Cisco 2911** | WAN routing, static routes, and NAT/PAT |
| **Cloud-PT** | Simulated ISP and external network connectivity |
| **Data Center** | Centralized network services and application servers |

<p align="center">
  <img src="assets/animations/network-divider.svg" alt="Animated network circuit divider" width="100%">
</p>

<p align="center">
  <img src="assets/diagrams/section-security.svg" alt="Network security section header" width="100%">
</p>

## 🔐 Security Implementation

<p align="center">
  <img src="assets/diagrams/security-3d.svg" alt="Isometric network security controls visualization" width="100%">
</p>

### 01 · Network Segmentation

Dedicated VLANs and IP subnets for IT, Finance, Human Resources, Operations, and the Data Center, reducing unnecessary communication between departments.

### 02 · DMZ & Access Control

A proposed or implemented isolated network segment for public-facing services, protected by **Access Control Lists (ACLs)** to restrict traffic and reduce lateral movement.

### 03 · Centralized AAA / RADIUS

Centralized authentication for administrative access to network devices using a RADIUS server, including fallback authentication policies where configured.

### 04 · Secure Device Management

Secure administrative access using **SSH version 2**, encrypted password configuration, and login warning banners. Telnet is disabled where hardening has been completed.

### 05 · NAT / PAT at the Network Edge

Address translation on the border router to allow internal hosts to access an external network through a shared public-facing address, subject to the simulated WAN configuration.

<p align="center">
  <img src="assets/animations/protocol-pulse.svg" alt="Animated network data flow divider" width="100%">
</p>

<p align="center">
  <img src="assets/diagrams/section-datacenter.svg" alt="Data center infrastructure section header" width="100%">
</p>

## 🖥️ Data Center Services

<p align="center">
  <img src="assets/diagrams/data-center-3d.svg" alt="Isometric 3D data center server racks with status indicators" width="100%">
</p>

| Server | Purpose |
|:--|:--|
| `SRV-DHCP-DNS` | Dynamic IP addressing and name resolution |
| `SRV-FTP-FILES` | File transfer services |
| `SRV-WEB` | Internal web services |
| `SRV-EMAIL` | Email services |
| `SRV-APP` | Internal application portal |

<p align="center">
  <img src="assets/animations/network-divider.svg" alt="Animated network circuit divider" width="100%">
</p>

<p align="center">
  <img src="assets/diagrams/project-goals.svg" alt="Network engineering project goals visual" width="100%">
</p>

## 🎯 Project Goals

- Apply enterprise network design principles.
- Implement VLAN segmentation and inter-VLAN routing.
- Configure centralized network services.
- Strengthen administrative access security.
- Practice ACLs, AAA/RADIUS, and NAT/PAT.
- Validate connectivity and security policies through practical testing.

---

<p align="center">
  <img src="assets/diagrams/section-security.svg" alt="Implementation note section divider" width="100%">
</p>

## ⚠️ Implementation Note

This README describes the intended architecture and security objectives. Features such as DMZ isolation, ACL enforcement, AAA/RADIUS, SSH hardening, and NAT/PAT should be listed as implemented only after they have been configured and tested in the Packet Tracer project.

**Nota de implementação:** Este README descreve a arquitetura planejada e seus objetivos de segurança. Recursos como isolamento de DMZ, ACLs, AAA/RADIUS, hardening SSH e NAT/PAT devem ser apresentados como implementados somente após serem configurados e testados no projeto.

---

<p align="center">
  <sub>ENTERPRISE NETWORK ENGINEERING · TECHNICAL DOCUMENTATION · CISCO PACKET TRACER</sub>
</p>
