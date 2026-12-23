# Hybrid Linux, Windows & Container Homelab Portfolio

**Aspiring Cloud & Infrastructure Engineer** | Building hands-on Linux, virtualization, networking, and cloud infrastructure labs from the ground up.

A multi-node, multi-architecture IT infrastructure homelab built on repurposed consumer hardware to practice real-world system administration, enterprise virtualization, container orchestration, network file storage, and security hardening.

> **Security Note:** All private IP addresses, hostnames, credentials, and sensitive configuration variables are sanitized from this repository. Local secrets are managed outside of version control.

---

## Architecture Overview

This lab separates **management**, **compute/virtualization**, and **network storage** across three physical nodes spanning ARM64 and x86_64 architectures:

```text
+-------------------------------------------------------------------+
|                   WORKSTATION / CONTROL PLANE                     |
|                     Apple Silicon Mac (ARM64)                     |
|  - Ed25519 SSH Key Auth & Local Port Forwarding (Bastion Tunnel)  |
|  - RDP Client (Windows App) & macOS Finder SMB Client             |
+---------------------------------+---------------------------------+
                                  |
            +---------------------+---------------------+
            | (Encrypted SSH / HTTPS / SMB over LAN)    |
            v                                           v
+---------------------------------------+   +---------------------------------------+
|     PRIMARY COMPUTE & HYPERVISOR      |   |    DEDICATED NAS & WORKER NODE 01     |
|     Intel Core i5 Laptop (x86_64)     |   |      Intel Celeron Laptop (x86_64)    |
|     Ubuntu 26.04 LTS | 8 GB | SSD     |   |    Ubuntu 24.04 LTS | 4 GB | 457 GB   |
+---------------------------------------+   +---------------------------------------+
| - Docker Engine & Portainer CE (Hub)  |   | - Docker Engine & Portainer Agent     |
| - Cockpit Web Console & KVM/QEMU      |   | - Samba (SMB) Network File Share      |
| - Isolated KVM NAT Subnet             |   |   (/srv/homelab: backups, ISOs, data) |
|   |-- VM 1: Windows 10 Pro            |   | - Host-Restricted UFW Firewall        |
|   |-- VM 2: Windows Server 2022       |   | - Tailscale Mesh VPN Node             |
+---------------------------------------+   +---------------------------------------+
```

---

## Infrastructure Stack

### 1. Control Plane Workstation (ARM64)
* **Role:** Administrative workstation, SSH bastion client, and cloud console terminal.
* **Key Practices:** Passwordless `Ed25519` SSH authentication (`~/.ssh/id_ed25519`), local SSH port forwarding (`ssh -L`) to reach internal virtual machines without exposing RDP ports to the LAN, and native SMB client integration.

### 2. Compute & Virtualization Node (`node-compute-01`, x86_64)
* **Host OS:** Ubuntu 26.04 LTS configured for headless lid-closed operation (`HandleLidSwitch=ignore`).
* **Container Orchestration:** Docker Engine managed via **Portainer CE** (`:9443`) acting as the central management hub.
* **Enterprise Hypervisor:** **KVM/QEMU** and `libvirt` managed via **Cockpit** (`:9090`) and `virsh` CLI:
  * **Windows 10 Pro VM:** Enterprise client workstation for Active Directory domain join, PowerShell, and Local Group Policy (`gpedit.msc`) labs.
  * **Windows Server 2022 VM:** Domain Controller candidate for Active Directory Domain Services (AD DS), DNS, DHCP, and GPO administration.
  * **State Management:** Baseline VM snapshots (`01-clean-install`) maintained for rapid rollback during destructive testing.

### 3. Dedicated NAS & Worker Node (`node-storage-01`, x86_64)
* **Host OS:** Ubuntu 24.04 LTS configured for headless operation.
* **Multi-Node Container Management:** Runs the lightweight **Portainer Agent** (`:9001`) connected to the primary Portainer hub.
* **Network Attached Storage (Samba / SMB):** Exposes structured storage directories (`/srv/homelab/{shared,vm-backups,isos,docker-data}`) with macOS Finder extensions (`vfs objects = fruit streams_xattr`) for cross-platform file access across macOS, Linux, and Windows guests.

---

## Security & Hardening Highlights

* **Zero-Trust SSH Tunneling:** Windows RDP (`3389`) is never exposed directly to the local network; administrative sessions traverse encrypted `ssh -L` local port forwards from the workstation through the Linux hypervisor.
* **Host-Restricted Firewalling (`ufw`):** The Portainer Agent port (`9001/tcp`) on the worker node accepts traffic exclusively from the primary compute node's static IP address (`ufw allow from <COMPUTE_NODE_IP> to any port 9001 proto tcp`).
* **Resilient Storage Mounting:** Non-critical mounts use `nofail` in `/etc/fstab` to prevent boot hangs if external storage devices are detached.

---

## Engineering Troubleshooting Log (Root-Cause Analysis)

### Case 1: Pre-Deployment S.M.A.R.T. Hardware Triage & Storage Re-Architecture
* **Symptom:** An external 2 TB USB enclosure (`Seagate ST2000LM007`) initially provisioned for shared lab storage failed to expose S.M.A.R.T. metrics under standard `smartctl` queries due to its USB-to-SATA bridge chip.
* **Investigation:** Passed the SCSI/ATA Translation flag (`sudo smartctl -d sat -a /dev/sdX`) to inspect raw drive attributes directly behind the USB bridge. Diagnostics revealed `SMART overall-health self-assessment test result: FAILED!`, **44,136 reallocated sectors** (`Reallocated_Sector_Ct` below threshold), and **272 pending/uncorrectable sectors**.
* **Resolution:** Immediately unmounted and retired the failing USB drive before placing lab workloads on it, audited the secondary worker node's internal drive via `smartctl` (confirming `PASSED` status with `0` reallocated/pending sectors), and re-architected the worker node into a dedicated Samba NAS tier.

### Case 2: KVM/QEMU Virtual Input Device Incompatibility on Windows Server 2022
* **Symptom:** During initial installation of Windows Server 2022 on a `q35` + UEFI virtual machine, neither mouse cursor tracking nor keyboard input responded in the VNC console.
* **Root Cause:** Windows Server 2022 installation media lacks out-of-box `virtio` input drivers during the initial Windows PE boot phase, and `q35` virtual USB HID routing caused input drops over noVNC.
* **Resolution:** Rebuilt the VM definition via `virt-install` using the classic `pc` (`i440FX`) machine chipset, SATA disk bus, `e1000` NIC emulation, and explicit USB tablet pointer input (`--input tablet,bus=usb`), restoring full cursor and keyboard responsiveness prior to enabling native RDP.

---

## Repository Structure

```text
.
├── README.md                  # Architecture overview, hardening, and RCA documentation
├── docker-stacks/             # Sanitized docker-compose.yml files deployed via Portainer
├── scripts/                   # Linux administration, backup (rsync), and health-check scripts
├── network-diagrams/          # Topology and VLAN/subnet documentation
└── troubleshooting-logs/      # Detailed post-mortems and command-line diagnostics
```

---

## Roadmap & Learning Tracks

* [x] **Phase 0 — Infrastructure & Hardware Triage:** Multi-node Linux setup, Portainer hub-and-spoke cluster, KVM hypervisor, S.M.A.R.T. disk validation, and Samba NAS deployment.
* [ ] **Phase 1 — Linux & Network Operations:** Automated `rsync` backup jobs over SSH, local DNS (`Pi-hole`), uptime monitoring (`Uptime Kuma`), and packet inspection (`tcpdump` / Wireshark).
* [ ] **Phase 2 — Windows Enterprise Administration:** Active Directory Domain Services (AD DS), DNS/DHCP roles, Organizational Units (OUs), and Group Policy Objects (GPO).
* [ ] **Phase 3 — Reverse Proxy & Infrastructure as Code:** Nginx Proxy Manager with internal TLS certificates and GitOps stack deployments.
* [ ] **Phase 4 — Hybrid Cloud Integration:** Connecting local lab infrastructure to AWS/Azure Free Tier instances via Tailscale mesh VPN.
