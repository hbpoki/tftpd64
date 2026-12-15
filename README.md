# Tftpd64

Download latest version from Releases:       
https://github.com/tftph/TFTPD64/releases/tag/v4.74

## Introduction

Tftpd64 is a compact, open-source multi-server utility for Windows that bundles a TFTP server, DHCP server and DHCP proxy, DNS server, SNTP server, and Syslog server together with matching client tools. Written for IPv4 and IPv6, it runs from a single executable with no installation, which makes it a practical choice for lab work, network deployment, and embedded device provisioning. Administrators use the built-in TFTP service to push firmware images, configuration files, and boot loaders to routers, switches, IP phones, thin clients, and single-board computers, while the DHCP component hands out addresses and PXE options for unattended network boot.

The application exposes fine-grained controls over transfer behavior: configurable root directory, read/write permissions, block size, timeout, and port selection, plus per-interface binding so a server instance stays off production subnets. The logging pane and Syslog forwarding capture each request, retransmission, and error, which simplifies fault isolation during rollout. All servers and clients share one console, so a technician can verify a TFTP download with the integrated client before touching a device. Because it installs cleanly as a Windows service, the same binary supports both ad-hoc debugging sessions and persistent, unattended infrastructure roles.

Tftpd64 is widely used in Cisco and MikroTik recovery procedures, PXE and WDS-adjacent boot environments, IoT fleet provisioning, and any workflow where a lightweight UDP transfer service is required without a full-blown server OS. Its small footprint suits USB-stick toolkits.

## Deploying Tftpd64 as a Windows Service with PXE and DHCP Options

Deploy Tftpd64 as a service for anything beyond a one-off transfer. Running the executable interactively ties every listener to the desktop session and stops all servers at logoff; the `-i` switch registers it with the Service Control Manager instead, and `-u` removes it. Before installing, create a dedicated root directory on fast local storage and grant the service account read access for downloads and write access only where uploads are expected, since TFTP has no authentication and any reachable host can read the entire tree.

Scope exposure deliberately. Use `-l` to bind the listeners to one interface address, or clear the binding in the settings dialog so the server does not answer on the management VLAN. Add inbound rules for UDP 69 and, when the DHCP role is active, UDP 67 and 68; keep 69 closed on the WAN side. For PXE, configure the DHCP scope with option 66 (next-server) pointing at the host and option 67 (bootfile) naming the loader, for example `pxelinux.0` or `ipxe.efi`, and keep the loader plus its dependencies in the root path. ProxyDHCP mode coexists with an existing DHCP server, supplying only boot parameters while addressing stays elsewhere. Record the root path and bound address in a change ticket; both are frequent causes of silent failures after migration.

---

###  Key Features

| Feature                  | Description                                      |
|--------------------------|--------------------------------------------------|
|  TFTP Server/Client    | Full option support (blksize, tsize, timeout)    |
|  DHCP Server           | Automatic & static IP assignment                 |
|  SNTP Server           | Simple Network Time Protocol                     |
|  Syslog Server         | Collect logs from network devices                |
|  DNS Server            | Basic DNS service                                |
|  Security Options      | Directory restrictions and interface filtering   |
|  Progress Bars         | Visual transfer progress                         |
|  Windows Service      | Can run as a background service                  |
|  IPv6 Ready            | Full IPv6 support                                |

---

###  Why Use Tftpd64?

- Extremely lightweight and portable
- No complex installation required
- Perfect for lab environments and firmware updates
- Excellent for Cisco, Juniper, HP and other network equipment
- Supports large file transfers (including > 4 GB in recent versions)
- Free and open source

---

Available editions:
- Standard portable version
- Installer version
- Windows Service version

---

### Quick Start

1. Download and extract (or install) Tftpd64
2. Run `tftpd64.exe`
3. Select the network interface
4. Configure the services you need (TFTP / DHCP / Syslog…)
5. Start using it

No installation is required for the portable version.
