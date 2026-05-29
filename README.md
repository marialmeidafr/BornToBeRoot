<div align="center">
  <a href="https://github.com/marialmeidafr/Born2BeRoot" target="_blank">
    <img src="https://raw.githubusercontent.com/danielleseragioli/42_duck_badges/main/badges/born2beroot_pin_bonus.png" width="150" height="150" alt="push swap duck badge" />
  </a>
</div>

<div align="center">
    <h1>Born2beRoot 🤖</h1>
</div>

Born2beRoot is a system administration and security project from 42 School. The goal is to set up a secure Linux virtual machine (VM) using a strict set of guidelines involving user management, firewall configuration, secure SSH access, and system monitoring.

<p align="center">
  <img src="https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExZHN1aGN1ODViaGxxajk5ZTFldDRkZ3BvbGx0cnlycjBsZGczNGxwZSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/1kkxWqT5nvLXupUTwK/giphy.gif" width="300" alt="fun gif"/>
</p>

## ✨ Features

- Secure SSH Configuration
- Firewall Setup with UFW
- User and Group Management
- Password Policy Enforcement
- LVM (Logical Volume Management)
- System Monitoring Script
- Cron Job Automation
- Sudo Usage Logging
- Network & System Info Reporting

## VM Integrity Verification and Setup Guide
Since in this project I built my VM and delivered the signature for the .vdi file, I will leave a guideline to help you replicate the process and ensure the integrity of the virtual machine as well.

### Creating the Virtual Machine 🛠
- [ ] Install **Debian** (netinst ISO amd64 from `https://www.debian.org/CD/netinst/`).
- [ ] Open **VirtualBox** -> New -> Name it -> Store in `/sgoinfre/`.
- [ ] RAM size: [your preference].
- [ ] Create Hard Disk (**VDI**), Dynamically allocated, 20 GB.
- [ ] Settings -> Storage -> Attach the ISO to the empty drive.

### Installing Debian 🌀
- [ ] Language: `English`, Location: `Portugal`, Keyboard: `American English`.
- [ ] **Hostname**: `mariaalm42`
- [ ] **Root Password**: `Maria42beRoot`
- [ ] **User**: `mariaalm` | **Username**: `mariaalm` | **Password**: `Maria42beUser`
- [ ] Clock: `Lisbon`.

### Partitioning & LVM 💿
- [ ] **Manual partition**:
    - `500mb` primary, mount point `/boot`.
    - Logical partition: max size, mount point `None`.
- [ ] **Encryption**: Configure encrypted volumes (`sda5`), passphrase: `Maria42beCrypt`.
- [ ] **LVM**: Create `LVMGroup`.
    - `root` (10g), `swap` (5g), `home` (5g).
- [ ] Set Mount points: `root` (/), `home` (/home), `swap` (swap area).

### Virtual Machine Setup ⚙️
- [ ] **Sudo**: `su -`, `apt install sudo`, reboot.
- [ ] **Users**: `adduser mariaalm`, `addgroup user42`, `adduser mariaalm sudo`, `adduser mariaalm user42`.
- [ ] **SSH**: `apt install openssh-server`. Edit `/etc/ssh/sshd_config`: `Port 4242`, `PermitRootLogin no`.
- [ ] **UFW**: `ufw enable`, `ufw allow 4242`.
- [ ] **Sudo Logs**: Create `/etc/sudoers.d/sudo_config` and `mkdir /var/log/sudo/`.
- [ ] **Password Policy**: Edit `/etc/login.defs` and `libpam-pwquality` in `/etc/pam.d/common-password`.

### Monitoring Script 🚨
- [ ] Create `monitoring.sh` in `/home/mariaalm/`.
- [ ] **Crontab**: `sudo crontab -u root -e` and add:
```bash
*/10 * * * * sh /home/mariaalm/monitoring.sh

```

### Helpful Resources 📚
For a deeper understanding and a comprehensive step-by-step guide to the project requirements, refer to the following resource:

👉 [Born2BeRoot Documentation & Guide](https://noreply.gitbook.io/born2beroot)
