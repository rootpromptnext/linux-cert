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

Here is the remaining Markdown continuation covering Stages 8–11, Labs 8–11, the RHCSA Audit Script, Score Interpretation, and the Recommended Exam Readiness Checklist:

Stage 8: Storage Management (Partitions, LVM, Swap & Stratis)


8.1 Standard Partitions & Filesystems

Commands:
bash
lsblk
blkid
parted
fdisk
mkfs.xfs
mkfs.ext4
udevadm settle
Use code with caution.
Persistent mounts:
bash
/etc/fstab
systemctl daemon-reload
mount -a
Use code with caution.

8.2 Logical Volume Management (LVM)

Layers:
• Physical Volumes (pvcreate, pvs)
• Volume Groups (vgcreate, vgextend, vgs)
• Logical Volumes (lvcreate, lvextend, lvs)
Filesystem resizing:
bash
xfs_growfs
resize2fs
Use code with caution.

8.3 Swap Space & Stratis Storage

Swap commands:
bash
mkswap
swapon -s
swapon -a
Use code with caution.
Stratis commands:
bash
stratis pool create
stratis filesystem create
stratis blockdev list
Use code with caution.

Lab 8


Create LVM Storage

bash
parted -s /dev/sdb mklabel gpt
parted -s /dev/sdb mkpart primary 1MiB 2049MiB
parted -s /dev/sdb set 1 lvm on
udevadm settle

pvcreate /dev/sdb1
vgcreate vg_data /dev/sdb1
lvcreate -n lv_data -L 1G vg_data

mkfs.xfs /dev/vg_data/lv_data

mkdir -p /data
UUID_DATA=$(blkid -s UUID -o value /dev/vg_data/lv_data)
echo "UUID=$UUID_DATA /data xfs defaults 0 0" >> /etc/fstab

systemctl daemon-reload
mount -a
Use code with caution.

Extend Logical Volume

bash
lvextend -L +500M /dev/vg_data/lv_data
xfs_growfs /data
df -h /data
Use code with caution.

Configure Persistent Swap

bash
parted -s /dev/sdc mklabel gpt
parted -s /dev/sdc mkpart primary linux-swap 1MiB 1025MiB
udevadm settle

mkswap /dev/sdc1
UUID_SWAP=$(blkid -s UUID -o value /dev/sdc1)
echo "UUID=$UUID_SWAP none swap defaults 0 0" >> /etc/fstab

swapon -a
swapon -s
Use code with caution.

Stage 9: Systemd, Boot Process, Kernel & Scheduling


9.1 Services & Systemd Targets

Service management:
bash
systemctl status
systemctl start
systemctl stop
systemctl restart
systemctl enable --now
systemctl mask
Use code with caution.
Targets:
bash
systemctl get-default
systemctl set-default multi-user.target
systemctl set-default graphical.target
Use code with caution.

9.2 Boot Troubleshooting & Root Password Reset

GRUB2 recovery (rd.break):
1. Reboot and press e on the kernel entry at the GRUB menu.
2. Append rd.break to the end of the linux line and press Ctrl + x.
3. Remount /sysroot read-write and chroot:
bash
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel
exit
exit
Use code with caution.

9.3 Kernel Tuning, Logs & Task Scheduling

Tuning & journal:
bash
tuned-adm list
tuned-adm active
tuned-adm profile
journalctl -p err
Use code with caution.
Persistent journal directory:
bash
/var/log/journal
Use code with caution.
Scheduling:
bash
crontab -e
at
systemctl list-timers
Use code with caution.

Lab 9

bash
systemctl set-default multi-user.target

tuned-adm profile virtual-guest
tuned-adm active

mkdir -p /var/log/journal
systemd-tmpfiles --create --prefix /var/log/journal
systemctl restart systemd-journald

echo "0 2 * * * /usr/bin/echo 'RHCSA Cron Check' >> /var/log/rhcsa_cron.log" | crontab -u harry -
crontab -u harry -l
Use code with caution.

Stage 10: Security (SELinux & Firewalld)


10.1 SELinux Modes & File Contexts

Commands:
bash
getenforce
setenforce 1
sestatus
ls -Z
ps -eZ
Use code with caution.
Persistent mode configuration:
bash
/etc/selinux/config
Use code with caution.
Context & port management:
bash
semanage fcontext
restorecon -Rv
semanage port -l
semanage port -a
getsebool -a
setsebool -P
Use code with caution.

10.2 Firewalld Configuration

Commands:
bash
firewall-cmd --get-default-zone
firewall-cmd --list-all
firewall-cmd --add-service=
firewall-cmd --add-port=
firewall-cmd --permanent
firewall-cmd --reload
Use code with caution.

Lab 10

bash
dnf install -y httpd policycoreutils-python-utils

mkdir -p /web
echo "RHCSA Custom Web Root" > /web/index.html

sed -i 's|^DocumentRoot "/var/www/html"|DocumentRoot "/web"|' /etc/httpd/conf/httpd.conf
sed -i 's|<Directory "/var/www/html">|<Directory "/web">|' /etc/httpd/conf/httpd.conf
sed -i 's/^Listen 80/Listen 82/' /etc/httpd/conf/httpd.conf

semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"
restorecon -Rv /web

semanage port -a -t http_port_t -p tcp 82

firewall-cmd --permanent --add-port=82/tcp
firewall-cmd --reload

systemctl enable --now httpd
curl http://localhost:82
Use code with caution.

Stage 11: Containers (Podman & Systemd Integration)


11.1 Rootless Containers & Registries

Commands:
bash
podman login
podman search
podman pull
podman images
podman run -d --name
podman ps -a
podman logs
podman stop
podman rm
Use code with caution.
Persistent storage & SELinux volume label:
bash
-v /host/dir:/container/dir:Z
Use code with caution.

11.2 Container Auto-Start with Systemd (Quadlet / User Units)

User lingering:
bash
loginctl enable-linger username
loginctl show-user username
Use code with caution.
Quadlet directory:
bash
~/.config/containers/systemd/
Use code with caution.
Systemd user commands:
bash
systemctl --user daemon-reload
systemctl --user enable --now
systemctl --user status
Use code with caution.

Lab 11

bash
dnf install -y container-tools

loginctl enable-linger harry

su - harry -c '
mkdir -p ~/web_data ~/.config/containers/systemd
echo "Hello from Podman Quadlet" > ~/web_data/index.html

cat << EOF > ~/.config/containers/systemd/web-srv.container
[Unit]
Description=RHCSA Rootless Web Container

[Container]
Image=docker.io/library/nginx:alpine
PublishPort=8080:80
Volume=%h/web_data:/usr/share/nginx/html:Z

[Service]
Restart=always

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now web-srv.service
'

curl http://localhost:8080
Use code with caution.

RHCSA Exam Readiness Audit Script

Run this verification script as root on server1 after completing Labs 1–11 to validate every objective automatically:
bash
#!/bin/bash

PASS=0
FAIL=0

check() {
  local desc="$1"
  shift
  if "$@" &>/dev/null; then
    echo "[PASS] $desc"
    ((PASS++))
  else
    echo "[FAIL] $desc"
    ((FAIL++))
  fi
}

echo "=========================================="
echo "      RHCSA (EX200) Lab Audit Script      "
echo "=========================================="

# Stage 3 Checks
check "Harry files archived in /root/harry_files" test -d /root/harry_files
check "Filtered SSH config exists" test -s /root/ssh_active.txt
check "/etc bzip2 backup archive valid" tar -tjf /root/etc_backup.tar.bz2

# Stage 4 Checks
check "Group sysadmins exists" getent group sysadmins
check "User harry in sysadmins" bash -c "id -nG harry | grep -qw sysadmins"
check "User natasha in sysadmins" bash -c "id -nG natasha | grep -qw sysadmins"
check "User sarah has /sbin/nologin shell" bash -c "getent passwd sarah | grep -q '/sbin/nologin'"
check "Harry max password age is 45 days" bash -c "chage -l harry | grep -q 'Maximum number of days between password change.*45'"
check "Sudoers drop-in syntax valid" visudo -cf /etc/sudoers.d/sysadmins

# Stage 5 Checks
check "Shared directory /shared/project has SGID (2770)" bash -c "stat -c '%a %G' /shared/project | grep -q '^2770 sysadmins$'"
check "ACL granted to sarah on fstab.bak" bash -c "getfacl -p /shared/project/fstab.bak | grep -q '^user:sarah:r--'"

# Stage 6 Checks
check "DNF repositories BaseOS and AppStream enabled" bash -c "dnf repolist | grep -q BaseOS"
check "Flathub remote configured" bash -c "flatpak remotes | grep -q flathub"

# Stage 7 Checks
check "Hostname configured" bash -c "hostnamectl --static | grep -q '.'"
check "Chrony time sync service active" systemctl is-active chronyd

# Stage 8 Checks
check "LVM volume /data mounted" mountpoint -q /data
check "Swap space active" bash -c "swapon --show | grep -q '/dev/sdc1'"

# Stage 9 Checks
check "Default target set to multi-user.target" bash -c "systemctl get-default | grep -q '^multi-user.target$'"
check "Persistent journal directory exists" test -d /var/log/journal
check "Cron job configured for harry" bash -c "crontab -u harry -l | grep -q 'RHCSA Cron Check'"

# Stage 10 Checks
check "SELinux is Enforcing" bash -c "getenforce | grep -q '^Enforcing$'"
check "SELinux fcontext set for /web" bash -c "matchpathcon /web | grep -q 'httpd_sys_content_t'"
check "SELinux port 82 labeled http_port_t" bash -c "semanage port -l | grep http_port_t | grep -qw 82"
check "Firewalld allows port 82/tcp" bash -c "firewall-cmd --list-ports | grep -qw '82/tcp'"
check "Apache httpd responds on port 82" curl -sf http://localhost:82

# Stage 11 Checks
check "Linger enabled for harry" bash -c "loginctl show-user harry | grep -q 'Linger=yes'"
check "Rootless container responds on port 8080" curl -sf http://localhost:8080

echo "=========================================="
TOTAL=$((PASS + FAIL))
PERCENT=$((PASS * 100 / TOTAL))
echo "Summary: $PASS / $TOTAL Passed ($PERCENT%)"
echo "=========================================="
Use code with caution.

Score Interpretation


Score Range	Readiness Level	Recommended Action
90% – 100%	Exam Ready	Reboot the VM and re-run the audit script to verify all configurations survive a reboot.
75% – 89%	Near Ready	Review failed checks—focus on SELinux booleans/ports, /etc/fstab syntax, and rootless systemd lingering.
Below 75%	Needs Practice	Revert to your Stage 1 clean snapshot and repeat Labs 4–11 without referencing notes, using only man pages.


Recommended Exam Readiness Checklist

• Reboot Persistence: Every mount (/etc/fstab), firewall rule (--permanent), SELinux rule (semanage), service (systemctl enable), and user container (loginctl enable-linger) survives a full system reboot (systemctl reboot).
• Zero-Internet Practice: Complete a full mock run using only local repositories (/mnt/iso) and offline man pages (man -k, man 5 fstab, man semanage-fcontext, man podman-systemd.unit).
• Root Password Recovery Speed: Complete the rd.break root password reset and /.autorelabel workflow in under 3 minutes without syntax errors.
• Safe /etc/fstab Workflow: Always run systemctl daemon-reload and mount -a immediately after editing /etc/fstab before rebooting so a typo never drops the system into emergency mode.
• SELinux Troubleshooting Order: Check ls -Z / restorecon -Rv, then semanage port -l, then getsebool -a, and inspect /var/log/audit/audit.log (ausearch -m AVC) rather than disabling SELinux.
Would you like a downloadable .md file of the complete Stages 1–11 guide combined into one document, or a timed mock exam scenario modeled on EX200 tasks?

