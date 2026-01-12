# Research Questions on Linux Administrations

---

## 1. Operating System Basics

### What are the key differences between Linux and other operating systems like Windows and macOS?

* **Linux** is open-source, free, highly customizable, and widely used on servers and cloud platforms.
* **Windows** is proprietary, user‑friendly, and popular for desktops, gaming, and enterprise applications.
* **macOS** is Unix‑based, proprietary, optimized for Apple hardware, and known for stability and design.

Key differences include licensing, customization, security, performance, and typical use cases.

---

### Describe the Linux file system hierarchy. What are the purposes of directories like /bin, /etc, and /home?

* **/bin** – Essential system binaries (basic commands like `ls`, `cp`, `mv`).
* **/etc** – System configuration files.
* **/home** – Personal directories for users.

Other important directories:

* **/root** – Home directory for the root user
* **/var** – Variable files like logs
* **/usr** – User-installed programs

---

### Explain the concept of a Linux distribution. Name at least three popular Linux distributions and their primary uses.

A Linux distribution (distro) is a packaged version of Linux that includes the kernel, system tools, and applications.

Examples:

* **Ubuntu** – Beginner-friendly, servers and desktops
* **CentOS / Rocky Linux** – Enterprise servers
* **Kali Linux** – Security and penetration testing

---

## 2. User and File Management

### How do you create and manage users and groups in Linux?

* Add user: `useradd username`
* Delete user: `userdel username`
* Modify user: `usermod options username`
* Add group: `groupadd groupname`
* Add user to group: `usermod -aG groupname username`

---

### What are file permissions in Linux? Explain the meaning of rwx and how to change permissions using chmod.

* **r** = read
* **w** = write
* **x** = execute

Permissions apply to **owner**, **group**, and **others**.

Change permissions:

* Symbolic: `chmod u+x file`
* Numeric: `chmod 755 file`

---

### How can you manage file ownership and groups using chown and chgrp commands?

* Change owner: `chown user file`
* Change owner and group: `chown user:group file`
* Change group only: `chgrp group file`

---

## 3. System Administration

### What are system services and daemons in Linux? How do you manage them using systemctl?

Services (daemons) are background processes like SSH or Apache.

Commands:

* Start: `systemctl start service`
* Stop: `systemctl stop service`
* Enable: `systemctl enable service`
* Status: `systemctl status service`

---

### Explain how to schedule tasks in Linux using cron and at.

* **cron** – Repeated scheduled tasks

  * Edit with: `crontab -e`
* **at** – One-time scheduled tasks

  * Example: `at 5pm`

---

### What is the purpose of the /etc/fstab file? How do you mount and unmount file systems?

* `/etc/fstab` defines file systems mounted at boot.
* Mount: `mount /dev/sdb1 /mnt`
* Unmount: `umount /mnt`

---

## 4. Networking

### Describe basic networking commands in Linux.

* `ifconfig` / `ip` – Network interfaces
* `ping` – Test connectivity
* `netstat` / `ss` – Network connections

---

### How do you configure a static IP address in Linux?

Edit network configuration files (e.g., Netplan on Ubuntu):

* `/etc/netplan/*.yaml`
  Apply changes with: `netplan apply`

---

### What are firewalls in Linux, and how do you configure them?

Firewalls control incoming and outgoing traffic.

* **iptables** – Low-level firewall rules
* **firewalld** – Dynamic firewall manager

Example:
`firewall-cmd --add-service=http --permanent`

---

## 5. Package Management

### What are package managers in Linux? Compare apt, yum, and dnf.

Package managers install and manage software.

* **apt** – Debian/Ubuntu
* **yum** – Older RHEL/CentOS
* **dnf** – Modern replacement for yum

---

### How do you install, update, and remove packages?

* Install: `apt install package`
* Update: `apt update && apt upgrade`
* Remove: `apt remove package`

---

## 6. Monitoring and Performance

### What tools monitor system performance?

* `top` / `htop` – Process monitoring
* `vmstat` – Memory statistics
* `iostat` – Disk I/O statistics

---

### How do you check disk usage and availability?

* Disk space: `df -h`
* Directory size: `du -sh folder`

---

## 7. Security

### Explain SSH and how to set it up.

SSH provides secure remote access.

* Install: `apt install openssh-server`
* Start: `systemctl start ssh`
* Connect: `ssh user@ip`

---

### What are SELinux and AppArmor?

They are Mandatory Access Control (MAC) systems that restrict program permissions to enhance security.

* **SELinux** – Used in RHEL-based systems
* **AppArmor** – Used in Ubuntu

---

## 8. Backup and Recovery

### How do you perform backups in Linux?

* `rsync` – Incremental backups
* `tar` – Archive files
* `dd` – Disk-level backups

---

### What are strategies for system recovery?

* Regular backups
* Bootable recovery media
* Snapshot tools (LVM, cloud snapshots)
* Log analysis and restore from backup

---


