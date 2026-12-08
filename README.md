# RHCSA (EX200) Syllabus & Lab Solution Guide

This guide follows a complete RHCSA (EX200) learning path from **RHEL installation through storage, security, networking, system administration, and automation**, aligned with the official Red Hat exam objectives.

---

# Stage 1: Lab Setup & RHEL Installation

## 1.1 Lab Environment Setup

Install either:

- VirtualBox
- VMware Workstation

Create the following virtual machines:

| VM | vCPUs | RAM | Disk |
|-----|-----|-----|-----|
| server1 | 2 | 2-4 GB | 20 GB |
| server2 | 2 | 2-4 GB | 20 GB |

Additional disks on **server1**:

- `/dev/sdb` → 5 GB
- `/dev/sdc` → 5 GB

## 1.2 RHEL Installation

Download:

- RHEL 10 (Developer Subscription)
- Rocky Linux (free alternative)

Configure through Anaconda Installer:

- Localization
- Installation Source
- Software Selection
  - Server with GUI
  - Minimal Install
- Storage Configuration
- Network & Hostname
- Root Password
- Initial User

### Lab 1

Install:

- `server1` → GUI
- `server2` → Minimal

Verify console switching:

```text
Ctrl + Alt + F2
Ctrl + Alt + F3
Ctrl + Alt + F4
Ctrl + Alt + F5
Ctrl + Alt + F6
```

Take clean VM snapshots.

---

# Stage 2: File System Navigation & Offline Documentation

## 2.1 Filesystem Hierarchy Standard (FHS)

| Directory | Purpose |
|------------|----------|
| `/` | Root filesystem |
| `/bin` | Essential user commands |
| `/sbin` | System administration commands |
| `/etc` | Configuration files |
| `/var` | Variable data |
| `/home` | User home directories |
| `/root` | Root user home |
| `/tmp` | Temporary files |
| `/opt` | Optional software |
| `/usr` | User applications |
| `/mnt` | Temporary mounts |
| `/media` | Removable media |
| `/boot` | Boot files |
| `/dev` | Device files |
| `/proc` | Process information |
| `/sys` | Kernel information |

## 2.2 Path Navigation & Listing

Common commands:

```bash
pwd
cd
cd ..
cd -
cd ~
ls
ls -la
ls -lh
ls -ld
```

Topics:

- Absolute paths
- Relative paths
- `./`
- `../`

## 2.3 Offline Documentation

Documentation tools:

```bash
man
man -k keyword
info command
command --help
```

Examples:

```bash
man 5 passwd
man 5 fstab
```

Documentation directory:

```bash
/usr/share/doc/
```

### Lab 2

```bash
cd /var/log
pwd

ls -la /etc/passwd /etc/shadow

ls /usr/share/doc/

man 5 passwd
man 5 fstab
```

---

# Stage 3: Essential File, Text & Stream Commands

## 3.1 File & Directory Operations

```bash
touch
mkdir -p
cp -a
mv
rm -rf
```

Links:

```bash
ln
ln -s
```

## 3.2 Text Editors & Viewing

View files:

```bash
cat
less
head
tail -f
```

Editors:

- vim
- nano

Common replacement:

```vim
:%s/old/new/g
```

## 3.3 I/O Redirection, Pipes & Regex

### Standard Streams

| Stream | Number |
|----------|-----------|
| stdin | 0 |
| stdout | 1 |
| stderr | 2 |

### Redirection

```bash
>
>>
2>
&>
/dev/null
```

### Pipes

```bash
|
tee
```

### Text Filters

```bash
grep
grep -v
grep -E
cut
sort
uniq
sed
awk
```

## 3.4 File Search & Archiving

### Search

```bash
find
```

Examples:

```bash
find -name
find -user
find -perm
find -size
find -exec
```

### Archives

```bash
tar
```

Compression:

```bash
tar -z
tar -j
tar -J
```

### Lab 3

#### Find Files Owned by Harry

```bash
mkdir -p /root/harry_files

find / -user harry -type f \
  -exec cp -a {} /root/harry_files/ \; \
  2>/dev/null
```

#### Filter SSH Configuration

```bash
grep -Ev '^\s*#|^\s*$' \
/etc/ssh/sshd_config \
> /root/ssh_active.txt
```

#### Backup `/etc`

```bash
tar -cjvf /root/etc_backup.tar.bz2 /etc
```

---

# Stage 4: Users, Groups & Privileged Access

## 4.1 Local Users & Groups

Important files:

```text
/etc/passwd
/etc/shadow
/etc/group
/etc/skel
```

### Groups

```bash
groupadd
groupmod
groupdel
```

### Users

```bash
useradd
usermod
userdel -r
```

Examples:

```bash
useradd -G groupname user
useradd -s /sbin/nologin user

usermod -aG group user
```

## 4.2 Password Aging & Sudo

### Password Management

```bash
passwd
```

### Password Aging

```bash
chage -M
chage -l
```

### Sudo

```bash
/etc/sudoers.d/
visudo -c
```

### Lab 4

```bash
groupadd sysadmins

useradd -G sysadmins harry
useradd -G sysadmins natasha

useradd -s /sbin/nologin sarah

echo "RedHat@123" | passwd --stdin harry
echo "RedHat@123" | passwd --stdin natasha
echo "RedHat@123" | passwd --stdin sarah

chage -M 45 harry

echo "%sysadmins ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/sysadmins

chmod 0440 /etc/sudoers.d/sysadmins

visudo -c
```

---

# Stage 5: Permissions, Default Umask & ACLs

## 5.1 Standard Permissions

Ownership:

```bash
chown
chgrp
```

Permissions:

```bash
chmod
```

Default umask:

```bash
umask 027
```

Configure in:

```text
/etc/profile
~/.bashrc
```

## 5.2 Special Permissions & ACLs

### SUID

```text
4000
```

### SGID

```text
2000
```

### Sticky Bit

```text
1000
```

### ACL Commands

```bash
setfacl
getfacl
```

### Lab 5

```bash
echo "umask 027" >> /home/harry/.bashrc

mkdir -p /shared/project

chown root:sysadmins /shared/project
chmod 2770 /shared/project

cp /etc/fstab /shared/project/fstab.bak

setfacl -m u:sarah:r-- /shared/project/fstab.bak

getfacl /shared/project/fstab.bak
```

---

# Stage 6: Software Management (RPM, DNF & Flatpak)

## 6.1 RPM & DNF Repositories

Repository location:

```bash
/etc/yum.repos.d/
```

Commands:

```bash
dnf install
dnf remove
dnf provides
rpm -qa
```

Repositories:

- BaseOS
- AppStream

## 6.2 Flatpak

Configure remotes:

```bash
flatpak remote-add
```

Manage applications:

```bash
flatpak install
flatpak uninstall
flatpak list
```

### Lab 6

#### Mount Installation ISO

```bash
mkdir -p /mnt/iso

echo "/dev/sr0 /mnt/iso iso9660 defaults,ro 0 0" >> /etc/fstab

systemctl daemon-reload
mount -a
```

#### Local Repository

```bash
cat << 'EOF' > /etc/yum.repos.d/local.repo
[BaseOS]
name=Local BaseOS
baseurl=file:///mnt/iso/BaseOS
enabled=1
gpgcheck=0

[AppStream]
name=Local AppStream
baseurl=file:///mnt/iso/AppStream
enabled=1
gpgcheck=0
EOF
```

```bash
dnf clean all
dnf repolist
```

#### Flatpak

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org

flatpak remotes
```

---

# Stage 7: Networking, Remote Access & Time Sync

## 7.1 IPv4/IPv6 & Hostname Resolution

Commands:

```bash
nmcli
hostnamectl
```

Files:

```bash
/etc/hosts
```

## 7.2 Remote Access & Networking Tools

```bash
ssh
scp
sftp
rsync
```

Diagnostics:

```bash
ip a
ip r
ss -tulnp
curl
```

## 7.3 Time Synchronization

```bash
timedatectl
chronyd
chronyc
```

Configuration file:

```bash
/etc/chrony.conf
```

### Lab 7

```bash
hostnamectl set-hostname example.com
```

```bash
CON=$(nmcli -t -f NAME con show | head -n1)

nmcli con mod "$CON" \
  ipv4.addresses 192.168.56.101/24 \
  ipv4.gateway 192.168.56.1 \
  ipv4.dns 192.168.56.1 \
  ipv4.method manual \
  ipv6.addresses 2001:db8::101/64 \
  ipv6.gateway 2001:db8::1 \
  ipv6.method manual \
  autoconnect yes

nmcli con up "$CON"
```

```bash
scp /root/ssh_active.txt root@192.168.56.102:/tmp/
```

```bash
sed -i '/^pool /d;/^server /d' /etc/chrony.conf

echo "server pool.ntp.org iburst" >> /etc/chrony.conf

systemctl enable --now chronyd
systemctl restart chronyd

chronyc sources
```

---

*Continue the same Markdown structure for Stages 8–11, Labs 8–11, Audit Script, Score Interpretation, and Recommended Exam Readiness Checklist exactly as shown in the formatted version above.*
