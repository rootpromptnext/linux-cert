# Linux Production Administrator Roadmap

> Goal: Become a Production Linux Administrator capable of building, operating, troubleshooting, securing, automating, and scaling Linux infrastructure in enterprise environments.

---

# Stage 1: Linux Foundations

## Objectives

- Install Linux servers
- Understand the Linux boot process
- Filesystem navigation
- Package management
- System documentation

## Lab Environment

Build the following servers:

```text
jump01
web01
app01
db01
```

## Core Commands

```bash
man
dnf
apt
journalctl
systemctl
```

## Deliverable

Build and manage four Linux servers remotely.

---

# Stage 2: User & Access Management

## Local User Administration

```bash
useradd
usermod
groupadd
passwd
userdel
```

## Central Authentication

Learn:

- LDAP
- FreeIPA
- Active Directory Integration
- SSSD
- Kerberos

## SSH Hardening

Common settings:

```bash
AllowUsers
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
```

## Labs

- Join a Linux host to Active Directory
- Configure SSH key authentication
- Configure Sudo access
- Disable root SSH login

## Deliverable

Implement a complete employee onboarding process.

---

# Stage 3: Storage Administration

## Standard Storage

```bash
parted
fdisk
mkfs.xfs
mkfs.ext4
mount
fstab
```

## Logical Volume Management (LVM)

```bash
pvcreate
vgcreate
lvcreate
lvextend
xfs_growfs
```

## Network Storage

### NFS

```bash
nfs-utils
```

### iSCSI

```bash
iscsiadm
```

### Multipathing

```bash
multipath -ll
```

## Enterprise Storage Platforms

- Dell EMC PowerStore
- NetApp
- Pure Storage
- HPE Alletra

## Labs

Build:

```text
NFS Server
iSCSI Target
LVM Expansion
Filesystem Resize
```

## Deliverable

Expand a production filesystem with zero downtime.

---

# Stage 4: Networking Administration

## Linux Networking

```bash
nmcli
ip
ss
tcpdump
ethtool
```

## Topics

### Network Bonding

```text
active-backup
802.3ad (LACP)
```

### VLANs

```text
802.1Q
```

### Routing

```bash
ip route
```

### DNS

```bash
dig
host
nslookup
```

## Load Balancing

- HAProxy
- NGINX
- F5 BIG-IP

## Labs

Build a 3-tier environment:

```text
HAProxy
Web Server
Database Server
```

## Deliverable

Deploy a highly available web application.

---

# Stage 5: Service Administration

## Systemd

```bash
systemctl
journalctl
systemd-analyze
```

## Web Servers

### Apache

```bash
httpd
```

### NGINX

```bash
nginx
```

## Databases

- PostgreSQL
- MariaDB
- MySQL

## File Services

- NFS
- Samba

## Messaging Systems

- RabbitMQ
- Kafka

## Deliverable

Deploy and support a complete application stack.

---

# Stage 6: Security Operations

## SELinux

```bash
getenforce
semanage
restorecon
ausearch
```

## Firewalld

```bash
firewall-cmd
```

## Package Integrity

```bash
rpm -Va
```

## Vulnerability Management Tools

- OpenSCAP
- Nessus
- Qualys
- Tenable

## Compliance Standards

- CIS Benchmarks
- NIST 800-53
- ISO 27001
- PCI-DSS

## Labs

- Harden a RHEL server
- Fix SELinux denials
- Implement CIS controls

## Deliverable

Pass a security audit.

---

# Stage 7: Monitoring & Logging

## Monitoring Platforms

### Open Source

- Prometheus
- Grafana
- Zabbix
- Nagios

### Enterprise

- Datadog
- Dynatrace
- New Relic

## Logging

### rsyslog

```bash
rsyslog
```

### Log Aggregation

- ELK Stack
- OpenSearch
- Splunk

## Labs

Deploy:

```text
Prometheus
Grafana
Node Exporter
AlertManager
```

## Deliverable

Build a 24x7 monitoring dashboard.

---

# Stage 8: Troubleshooting & Incident Management

## CPU Troubleshooting

```bash
top
htop
mpstat
pidstat
```

## Memory Troubleshooting

```bash
free
vmstat
sar
```

## Disk Troubleshooting

```bash
iostat
iotop
df
du
```

## Network Troubleshooting

```bash
tcpdump
iftop
ss
traceroute
```

## Incident Scenarios

- High CPU Usage
- Memory Leak
- Full Filesystem
- Network Outage
- NFS Hang
- DNS Failure
- Service Crash

## Deliverable

Perform Root Cause Analysis (RCA) for major incidents.

---

# Stage 9: Automation

## Bash Scripting

```bash
bash
sed
awk
jq
```

## Python for Linux Administrators

Topics:

```python
subprocess
paramiko
requests
os
shutil
```

## Ansible

### Core Topics

```yaml
Inventories
Playbooks
Roles
Variables
Templates
Vault
```

## Labs

Automate:

- User Management
- Package Installation
- Service Deployment
- Server Hardening
- Configuration Backups

## Deliverable

Deploy and manage servers with zero-touch automation.

---

# Stage 10: Containers

## Podman

```bash
podman
buildah
skopeo
```

## Docker

```bash
docker
docker compose
```

## Image Registries

- Harbor
- Quay
- Artifactory

## Labs

Deploy:

```text
NGINX
PostgreSQL
Redis
```

## Deliverable

Run application workloads inside containers.

---

# Stage 11: Cloud Linux Administration

## AWS

Services:

- EC2
- EBS
- VPC
- Route53
- ELB
- IAM

## Azure

Services:

- Virtual Machines
- Storage Accounts
- Network Security Groups
- Azure Monitor

## Google Cloud Platform

Services:

- Compute Engine
- Cloud Storage
- Cloud DNS

## Labs

Build:

```text
Web Tier
Application Tier
Database Tier
```

## Deliverable

Deploy a production-ready cloud infrastructure.

---

# Stage 12: DevOps Platform Operations

## Source Control

```bash
git
```

Platforms:

- GitHub
- GitLab
- Azure DevOps

## CI/CD

- Jenkins
- GitHub Actions
- GitLab CI/CD
- Azure Pipelines

## Infrastructure as Code

### Terraform

```bash
terraform
```

### OpenTofu

```bash
tofu
```

## Labs

Provision:

```text
VMs
Networks
Storage
Security Groups
```

Automatically through code.

## Deliverable

Rebuild infrastructure entirely from version-controlled code.

---

# Stage 13: High Availability & Disaster Recovery

## Clustering

### Pacemaker

### Corosync

## Database Replication

### PostgreSQL

### MySQL

## Backup Solutions

- Veeam
- Bacula
- Restic
- Velero

## Disaster Recovery Exercises

- Recover a filesystem
- Recover a database
- Recover a virtual machine
- Restore from backup

## Deliverable

Meet organizational RTO and RPO requirements.

---

# Stage 14: Production Linux Administrator Capstone

## Build Complete Enterprise Environment

### Infrastructure

```text
2 Load Balancers
2 Web Servers
2 Application Servers
2 Database Servers
```

### Platform Services

```text
Monitoring Stack
Central Logging
Identity Management
DNS
NTP
Backup System
```

### Automation

```text
Ansible
Terraform
Git
CI/CD
```

## Requirements

- SELinux Enforcing
- CIS Hardened
- Monitoring Enabled
- Centralized Logging
- Automated Backups
- HA Database
- Infrastructure as Code
- Disaster Recovery Plan

## Deliverables

### Operations Runbook

Document:

- Build Procedures
- Backup Procedures
- Recovery Procedures
- Incident Response Procedures
- Change Management Procedures

### Monitoring Dashboard

Include:

- CPU
- Memory
- Disk
- Network
- Application Health

### Backup Validation

Perform:

```text
Backup
Restore
Recovery Test
```

### Security Validation

Verify:

```text
SELinux
Firewall
Patch Compliance
Vulnerability Scan
```

---

# Suggested Certification Roadmap

## Foundation

```text
RHCSA
Linux Essentials
```

## Intermediate

```text
RHCE
LPIC-2
LFCS
```

## Advanced

```text
LFCE
RHCA
CKA
AWS SysOps
Azure Administrator
```

---

# Career Progression

```text
Linux Administrator
        ↓
Production Linux Administrator
        ↓
Senior Linux Engineer
        ↓
Infrastructure Engineer
        ↓
DevOps Engineer
        ↓
Site Reliability Engineer (SRE)
        ↓
Platform Engineer
```

---

# Final Goal

By completing all 14 stages, you should be able to:

- Build Linux environments from scratch
- Manage enterprise storage and networking
- Troubleshoot production incidents
- Secure Linux systems
- Automate administration tasks
- Operate containers and cloud workloads
- Implement monitoring and logging
- Deploy highly available services
- Manage disaster recovery and business continuity
- Run enterprise Linux infrastructure at scale
