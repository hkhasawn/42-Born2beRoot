*This activity has been created as part of the 42 curriculum by hkhasawn.*

# Born2BeRoot

## Description

Born2BeRoot is a system administration project from the 42 curriculum.  
The goal of the project is to set up a secure virtual machine following strict security rules and best practices.

The activity focuses on learning the fundamentals of Linux system administration, including:
- Virtual machine management
- Disk partitioning with LVM
- User and group management
- System security configuration
- Network services configuration
- Monitoring automation using scripts

The system must be installed using Debian or Rocky Linux with no graphical interface.

---

## Instructions

### Installation

1. Create a Virtual Machine using VirtualBox.
2. Install Debian with a minimal installation (no GUI).
3. Configure disk partitions using **LVM**.
4. Create a user and configure the required groups.
5. Configure SSH to run on port **4242** and disable root login.
6. Enable and configure the firewall.
7. Configure password policies and sudo rules.
8. Create a monitoring script that displays system information.
9. Configure cron to execute the script every **10 minutes**.

### Execution

The monitoring script is located at:


It runs automatically every **10 minutes** using cron and displays system information using the `wall` command.

---

## Project Description

### Operating System Choice

This project uses **Debian** as the operating system.

#### Debian

Pros:
- Very stable
- Large community
- Extensive documentation
- Widely used in servers

Cons:
- Packages may not always be the newest versions

#### Rocky Linux

Pros:
- Enterprise level stability
- Binary compatible with Red Hat Enterprise Linux

Cons:
- Smaller community compared to Debian
- Less documentation available for beginners

Debian was chosen because of its simplicity, stability, and strong community support.

---

## System Design Choices

### Disk Partitioning

Logical Volume Manager (LVM) was used for flexible disk management.

Partitions created:
- `/boot`
- `/`
- `/home`
- `/var`
- `/tmp`
- `swap`

LVM allows partitions to be resized and managed more easily compared to traditional partitions.

---

### Security Policies

Security was configured with the following rules:

- SSH runs on port **4242**
- Root login via SSH is disabled
- Firewall enabled using UFW
- Password policies enforced
- Sudo command usage logged
- Monitoring script running periodically

---

### User Management

A user account was created:


User groups:
- sudoA Project description section must also explain the choice of operating system (Debian
or Rocky), with their respective pros and cons. It must indicate the main design choices
made during the setup (partitioning, security policies, user management, services installed)
as well as a comparison between:
◦ Debian vs Rocky Linux
◦ AppArmor vs SELinux
◦ UFW vs firewalld
◦ VirtualBox vs UTM
- user42

Root access is restricted and administrative tasks are performed through `sudo`.

---

## Technology Comparisons

### Debian vs Rocky Linux

| Debian | Rocky Linux |
|------|------|
| Community driven | Enterprise focused |
| Huge package repositories | Enterprise stability |
| Easier for beginners | Used in enterprise servers |

---

### AppArmor vs SELinux

| AppArmor | SELinux |
|------|------|
| Simpler configuration | More powerful security control |
| Easier to manage | More complex |
| Used by Debian | Used by Rocky / RedHat systems |

---

### UFW vs firewalld

| UFW | firewalld |
|------|------|
| Simple firewall interface | More advanced firewall management |
| Easy to configure | Used in enterprise distributions |
| Used by Debian | Used by Rocky / RedHat |

---

### VirtualBox vs UTM

| VirtualBox | UTM |
|------|------|
| Cross-platform virtualization | Mainly for macOS |
| Widely used for development | Lightweight |
| Good compatibility | Simpler interface |

VirtualBox was chosen because it is stable and commonly used in development environments.

---

## Resources

Documentation used during this project:

- Debian documentation  
https://www.debian.org/doc/

- LVM documentation  
https://wiki.debian.org/LVM

- SSH documentation  
https://man.openbsd.org/sshd

- UFW documentation  
https://help.ubuntu.com/community/UFW

- Cron documentation  
https://man7.org/linux/man-pages/man5/crontab.5.html

### AI Usage

Artificial intelligence tools were used for:
- Understanding system administration concepts
- Reviewing configuration steps
- Explaining Linux commands and configuration files
