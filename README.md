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
|----|--------|--------|--------|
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

# Stage 8: Storage Management (Partitions, LVM, Swap & Stratis)

## 8.1 Standard Partitions & Filesystems

```bash
lsblk
blkid
parted
fdisk
mkfs.xfs
mkfs.ext4
udevadm settle
```

Persistent mounts:

```bash
/etc/fstab
systemctl daemon-reload
mount -a
```

## 8.2 Logical Volume Management (LVM)

Layers:

- Physical Volumes (`pvcreate`, `pvs`)
- Volume Groups (`vgcreate`, `vgextend`, `vgs`)
- Logical Volumes (`lvcreate`, `lvextend`, `lvs`)

Filesystem resizing:

```bash
xfs_growfs
resize2fs
```

## 8.3 Swap Space & Stratis Storage

Swap commands:

```bash
mkswap
swapon -s
swapon -a
```

Stratis commands:

```bash
stratis pool create
stratis filesystem create
stratis blockdev list
```

### Lab 8

#### Create LVM Storage

```bash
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
```

# Stage 9: Systemd, Boot Process, Kernel & Scheduling

## 9.1 Services & Systemd Targets

### Service Management

```bash
systemctl status
systemctl start
systemctl stop
systemctl restart
systemctl enable --now
systemctl mask
```

### Targets

```bash
systemctl get-default
systemctl set-default multi-user.target
systemctl set-default graphical.target
```

## 9.2 Boot Troubleshooting & Root Password Reset

### GRUB2 Recovery (`rd.break`)

1. Reboot and press **e** on the kernel entry at the GRUB menu.
2. Append `rd.break` to the end of the `linux` line and press **Ctrl + x**.
3. Remount `/sysroot` read-write and chroot:

```bash
mount -o remount,rw /sysroot
chroot /sysroot

passwd root

touch /.autorelabel

exit
exit
```

## 9.3 Kernel Tuning, Logs & Task Scheduling

### Tuning & Journal

```bash
tuned-adm list
tuned-adm active
tuned-adm profile

journalctl -p err
```

### Persistent Journal Directory

```bash
/var/log/journal
```

### Scheduling

```bash
crontab -e
at
systemctl list-timers
```

### Lab 9

```bash
systemctl set-default multi-user.target

tuned-adm profile virtual-guest
tuned-adm active

mkdir -p /var/log/journal
systemd-tmpfiles --create --prefix /var/log/journal

systemctl restart systemd-journald
```

```bash
echo "0 2 * * * /usr/bin/echo 'RHCSA Cron Check' >> /var/log/rhcsa_cron.log" | crontab -u harry -

crontab -u harry -l
```

---

# Stage 10: Security (SELinux & Firewalld)

## 10.1 SELinux Modes & File Contexts

### Commands

```bash
getenforce
setenforce 1
sestatus

ls -Z
ps -eZ
```

### Persistent Mode Configuration

```bash
/etc/selinux/config
```

### Context & Port Management

```bash
semanage fcontext
restorecon -Rv

semanage port -l
semanage port -a

getsebool -a
setsebool -P
```

## 10.2 Firewalld Configuration

### Commands

```bash
firewall-cmd --get-default-zone
firewall-cmd --list-all

firewall-cmd --add-service=
firewall-cmd --add-port=

firewall-cmd --permanent
firewall-cmd --reload
```

### Lab 10

```bash
dnf install -y httpd policycoreutils-python-utils

mkdir -p /web

echo "RHCSA Custom Web Root" > /web/index.html
```

```bash
sed -i 's|^DocumentRoot "/var/www/html"|DocumentRoot "/web"|' \
/etc/httpd/conf/httpd.conf

sed -i 's|<Directory "/var/www/html">|<Directory "/web">|' \
/etc/httpd/conf/httpd.conf

sed -i 's/^Listen 80/Listen 82/' \
/etc/httpd/conf/httpd.conf
```

```bash
semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"

restorecon -Rv /web*
semanage port -a -t http_port*t -p tcp 82
*``

```bash
firewall-cmd --*ermanent --add-port=82/tcp

*irewall-cmd --reload

systemctl en*ble --now httpd
```

```bash
*url http://localhost:82
```

---

* Stage 11: Containers (Podman &*Systemd Integration)

## 11.1 Root*ess Containers & Registries

### C*mmands

```*ash
podman login
podman search
*odman pull
podman images

*odman run -d --name

podman*ps -a
podman logs

podman*stop
podman rm
```

### Persistent*Storage & SELinux Volume Label

``*bash
-v /host/dir:/container/dir:*
```

## 11.2 Container*Auto-Start with Systemd (Quadlet /*User Units)

### User Lingering

`*`bash*loginctl enable-linger username
lo*inctl show-user username
```

### *uadlet Directory*
```bash
~/.config/containers/syst*md/
```

### Systemd User Commands*
```bash
systemctl --user daemon-r*load*systemctl --user enable*--now
systemctl --user status
``*

### Lab 11

```bash
dn* install -y container-tools

login*tl enable*linger harry
```

```bash
*u - harry -c '
mkdir -p*~/web_data ~/.config/containers/sy*temd

echo "Hello from Podman Quad*et" > ~/web_data/index.html

cat <* EOF >*~/.config/containers/systemd/web-s*v.container
[Unit]
Description=RHC*A Rootless Web Container

[Contain*r]
Image=docker.io*library/nginx:alpine
*ublishPort=8080:80
Volume=%*/web_data:/usr/share/nginx/html:*

[Service]
Restart=always

*Install]
WantedBy=default.target
E*F

systemctl --user daemon-reload
*ystemctl*--user enable --now web-srv.servic*
'
```

```bash
curl http://localh*st*8080
```

---

# RHCSA*Exam Readiness Audit Script

Run*this verification script as **root** on ***erver1** after completing Labs 1–1*.

```bash
#!/bin/bash

PASS=*
FAIL=0

check() {
 local*desc="$1"
 shift

 if "$@" &*/dev/null; then
   echo "*PASS] $desc"
   ((PASS++))
 else*   echo "[FAIL] $desc"
  *((FAIL++))
 fi
}

echo "==========*=====================*========="
echo " RHCSA (EX200) La* Audit Script "
echo "============*============================="

* Stage 3 Checks

check "Harry file**archived in /root/harry_files" \
*est -d /root/harry_files

*heck "Filtered SSH config exists" *
test -s /root/ssh_active.txt

che*k "/*tc bzip2 backup archive valid" \
t*r -tjf /root/etc_backup.tar.bz*

# Stage 4 Checks

check "*roup sysadmins exists" \
getent gr*up sys*dmins

check "User harry in sysadm*ns" \
bash -c "id -nG*harry | grep -qw sysadmins"

check*"User natasha in sysadmins" \
bash*-c "id -nG natasha |*grep -qw sysadmins"

check "User s*r*h has /sbin/nologin shell"*\
bash -c "getent passwd sarah*| grep -q '/sbin/nologin*"

check "*arry max password age is 45 days" *
bash -c "chage -l harry | grep -q*'Maximum number of days between pa*sword change.*45'"

check "Sudoers*drop-in syntax valid"*\
visudo -cf /etc/sudoers*d/sysadmins

# Stage 5 Checks

*heck "Shared directory /shared/pro*ect has SGID*(2770)" \
bash -c "stat*-c '%a %G' /shared/project*| grep -q '^2770 sysadmins$*"

check "ACL granted to sarah on*fstab.bak" \
bash -c "*etfacl -p /shared/project/fstab*bak | grep -q '^user:sarah*r--'"

# Stage 6 Checks

*heck "DNF repositories BaseOS and *ppStream enabled" \
bash -c "dnf r*polist | grep -q BaseOS"

check "F*athub remote configured* \
bash -c*"flatpak remotes | grep -q fl*thub"

# Stage 7 Checks

check*"Hostname configured" \
bash -c "h*stname*tl --static | grep -q '.'"

check*"Chrony time sync service active" *
systemctl is-active chronyd

# St*ge 8 Checks

check "LVM volume /da*a mounted" \
mountpoint -q /data

*heck*"Swap space active" \
bash -c "*wapon --show | grep -q '/dev*sdc1'"

# Stage 9 Checks*
check "Default target set to mult*-user.target" \
bash -c "systemctl*get-default | grep -q '^multi-user*target$'*

check "Persistent journal direct*ry exists" \
test -d /var/log/jour*al

check "*ron job configured for harry" \
ba*h -c "crontab -u harry -* | grep -q 'RHCSA Cron Check*"

# Stage 10 Checks

check "*ELinux is Enforcing" \
bash -c*"getenforce | grep -q '^Enforcing*'"

check "SELinux fcontext set*for /web" \
bash -c "match*athcon /web | grep -q 'http*_sys_content_t'"

check "SELinux*port 82 labeled http_port_t" \
bas**-c "semanage port -l | grep*http_port_t | grep -qw 82"

*heck "Firewalld allows port 82/t*p" \
bash -c "firewall-c*d --list-ports | grep -qw '*2/tcp'"

check "Apache httpd*responds on port 82" \
curl -sf ht*p://localhost:82*
# Stage 11*Checks

check "Linger enabled for *arry* \
bash -c "loginctl show-user*harry | grep -q 'Linger=yes*"

check "Rootless container respo*ds on port*8080" \
curl -sf http://*ocalhost:8080

echo "=============*============================"

TOT*L=$((PASS + FAIL))
PERCENT=$((PASS** 100 / TOTAL))

echo "*ummary: $PASS / $TOTAL Passed ($PE*CENT%)"

echo "===================*======================"
```

*--

# Score Interpretation

| Scor* Range | Readiness Level | Recomme*ded Action |
|------------|-------*--------|-------------------|
| 90* – 100% | Exam Ready | Reboot the *M and re-run the audit script to v*rify all configurations survive a *eboot. |
| 75% – 89% | Near Ready * Review failed checks. Focus on SE*inux booleans/ports, `/etc/fstab` *yntax, and rootless systemd linger*ng. |
| Below 75% | Needs Practice*| Revert to your Stage 1 clean sna*shot and repeat Labs 4–11 without *eferencing notes, using only man p*ges. |

---

# Recommended Exam Re*diness Checklist

- **Reboot Persi*tence**  
  Every mount (`/etc/fst*b`), firewall rule (`--permanent`)* SELinux rule (`semanage`), servic* (`systemctl enable`), and user co*tainer (`loginctl enable-linger`) *urvives a full system reboot:

```*ash
systemctl reboot
```

- **Zero*Internet Practice**  
  Complete a*full mock run using only local rep*sitories (`/mnt/iso`) and offline *ocumentation:

```bash
man -k
man * fstab
man semanage-fcontext
man p*dman-systemd.unit
```

- **Root Pa*sword Recovery Speed**  
  Complet* the `rd.break` root password rese* workflow, including:

```bash
pas*wd root
touch /.autorelabel
```

i**under 3 minutes without syntax err*rs.

- **Safe `/etc/fstab` Workflo***  
  Always verify changes immed*ately:

```bash
systemctl daemon-r*load
mount -a
```

before rebootin*.

- **SELinux Troubleshooting Ord*r**

1. Check contexts*

```bash
ls -Z
restorecon*-Rv
```

2. Check SELinux*ports:

```bash
semanage port -l*```

3. Check booleans:

*``bash
getsebool -a
``*

4. Inspect AVC den*als:

```bash
ausearch -m AVC*```

5. Review*audit logs:

```bash
*var/log/audit/audit.log
``*

**Do not disable SELinux***less explicitly required for tro***eshooting in a controlled lab en***onment.**

---

# RHCSA EX200 Fi*al*Practice Flow*
1. Install RHEL
2. Configure*local repositories
3. Create*users/groups
4. Configure sudo*5. Configure permissions and*ACLs
6. Configure networking*7. Configure chrony
8. Create*partitions and LVM
9. Configure sw*p
*0. Configure SELinux contexts and *orts
11. Configure firewalld
12. C*nfigure systemd services
13.*Configure cron jobs
14. Deploy*a Podman container
15. Reboot and verify everything persists
16. Run the audit script and target **90%+ readiness**


# Stage 12: RHCSA Mock Exam (EX200 Simulation)

**Duration:** 2.5 Hours  
**Passing Target:** Complete at least 80% of tasks without notes.

## Exam Rules

- Use only:
  - `man`
  - `--help`
  - `/usr/share/doc`
- No internet access.
- All configurations must survive a reboot.
- SELinux must remain Enforcing.
- Verify every task before moving to the next.

---

# Environment

Server: `server1`

Additional disks available:

- `/dev/sdb` → 5 GB
- `/dev/sdc` → 5 GB

Assume local repositories are already available.

---

# Task 1: User and Group Administration

Create the following groups:

| Group |
|---------|
| admins |
| developers |

Create the following users:

| User | Secondary Group |
|--------|----------------|
| alice | admins |
| bob | developers |
| carol | developers |

Requirements:

- alice password: `RedHat@123`
- bob password: `RedHat@123`
- carol password: `RedHat@123`
- Set maximum password age for alice to 60 days.
- Configure members of admins to execute sudo commands without password prompts.

### Verification

```bash
id alice
id bob
id carol

chage -l alice
sudo -l -U alice
```

---

# Task 2: Directory Permissions and ACLs

Create directory:

```text
/projects
```

Requirements:

- Owner: root
- Group: developers
- SGID enabled
- Group members can create files.
- Others have no access.

Create file:

```text
/projects/design.txt
```

Grant:

- alice → read-only ACL

### Verification

```bash
stat /projects
getfacl /projects/design.txt
```

---

# Task 3: Archive Operations

Create archive:

```text
/root/etc_backup.tar.gz
```

containing:

```text
/etc
```

Then verify archive contents without extracting.

### Verification

```bash
tar -tzf /root/etc_backup.tar.gz
```

---

# Task 4: Network Configuration

Configure static IPv4:

| Parameter | Value |
|------------|---------|
| Address | 192.168.56.110 |
| Prefix | /24 |
| Gateway | 192.168.56.1 |
| DNS | 192.168.56.1 |

Set hostname:

```text
exam.example.com
```

### Verification

```bash
hostnamectl

ip a

ip r
```

---

# Task 5: Chrony Configuration

Configure Chrony using:

```text
pool.ntp.org
```

Requirements:

- Enable service
- Start service
- Confirm synchronization source

### Verification

```bash
chronyc sources
systemctl status chronyd
```

---

# Task 6: Storage Management

Using `/dev/sdb`:

Create:

| Layer | Name |
|---------|---------|
| PV | /dev/sdb1 |
| VG | vg_exam |
| LV | lv_data |

Requirements:

- LV Size: 1G
- Filesystem: XFS
- Mountpoint: `/examdata`
- Persistent after reboot

### Verification

```bash
lsblk

vgs

lvs

mount | grep examdata
```

---

# Task 7: Create Persistent Swap

Using `/dev/sdc`

Requirements:

- Create 1G swap partition
- Activate immediately
- Persist through reboot

### Verification

```bash
swapon --show
free -h
```

---

# Task 8: Systemd and Scheduling

Requirements:

- Default target: `multi-user.target`
- Configure cron job for alice

Cron task:

```text
Every day at 01:30
Append "RHCSA Exam Test"
to /var/log/exam.log
```

### Verification

```bash
systemctl get-default

crontab -u alice -l
```

---

# Task 9: SELinux

Create web content directory:

```text
/examweb
```

File:

```text
/examweb/index.html
```

Requirements:

- Content:

```text
RHCSA Mock Exam
```

- Correct SELinux context for Apache access.

### Verification

```bash
ls -Zd /examweb

matchpathcon /examweb
```

---

# Task 10: Apache Service

Install Apache.

Requirements:

- Document Root:

```text
/examweb
```

- Listen Port:

```text
8088
```

- SELinux configured correctly.
- Service enabled and started.

### Verification

```bash
curl http://localhost:8088
```

Expected Output:

```text
RHCSA Mock Exam
```

---

# Task 11: Firewalld

Allow:

```text
TCP 8088
```

Requirements:

- Permanent rule
- Reload firewall

### Verification

```bash
firewall-cmd --list-ports
```

Expected:

```text
8088/tcp
```

---

# Task 12: Podman Container

As user `alice`:

Requirements:

- Enable lingering.
- Deploy rootless nginx container.
- Container name:

```text
exam-nginx
```

- Expose:

```text
9090 -> 80
```

- Serve content from:

```text
~/site/index.html
```

Content:

```text
Hello RHCSA
```

### Verification

```bash
curl http://localhost:9090
```

Expected:

```text
Hello RHCSA
```

---

# Task 13: Reboot Persistence Test

Reboot system:

```bash
systemctl reboot
```

After reboot verify:

### Storage

```bash
mount | grep examdata
swapon --show
```

### Services

```bash
systemctl is-enabled httpd
systemctl is-enabled chronyd
```

### SELinux

```bash
getenforce
```

Expected:

```text
Enforcing
```

### Firewall

```bash
firewall-cmd --list-ports
```

### Container

```bash
curl http://localhost:9090
```

---

# Mock Exam Scoring

| Section | Points |
|----------|---------|
| Users & Groups | 10 |
| ACLs & Permissions | 10 |
| Archive Management | 5 |
| Networking | 10 |
| Chrony | 5 |
| LVM Storage | 15 |
| Swap | 5 |
| Systemd & Cron | 10 |
| SELinux | 10 |
| Apache | 10 |
| Firewalld | 5 |
| Podman | 15 |
| Total | 100 |

---

# RHCSA Pass Guide

| Score | Status |
|---------|---------|
| 90–100 | Exam Ready |
| 80–89 | Likely Pass |
| 70–79 | Borderline |
| Below 70 | Repeat Mock Exam |

---

# Stage 13 Preview (Advanced EX200 Speed Drills)

The next stage focuses on:

1. 15-minute User/Group challenge
2. 15-minute Storage challenge
3. 15-minute SELinux challenge
4. 15-minute Networking challenge
5. 30-minute Full Recovery challenge
6. 1-hour Complete RHCSA Speed Run

Goal: Complete all common EX200 tasks from memory with no notes and no internet access.
