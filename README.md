*Ce projet a été créé dans le cadre du cursus 42 par <msellami>*
# Born2beroot
## Description

Born2beroot is a system administration project whose goal is to introduce students to virtualization, Linux system configuration, and fundamental security practices.  
The project consists of setting up a **virtual machine** following strict requirements: mandatory OS choice between **Debian** or **Rocky Linux**, creation of users and groups,
 secure password and sudo policies, partitioning scheme, configuration of essential services, and implementation of security rules 
 (firewall + Mandatory Access Control system such as AppArmor or SELinux).

The project aims to teach:
- Installation a"physical idnd configuration of a UNIX-like OS  
- User privilege management  
- Password and sudo policies  
- Service management  
- Firewall configuration  
- System monitoring through a custom **monitoring script**  
- The basics of virtualization (VirtualBox or UTM)

##Instructions

### 1. **Installation**

1. Install your virtualization software (VirtualBox or UTM depending on your host system).
2. Download the ISO for your chosen OS (Debian or Rocky Linux).
3. Create a new VM following the project’s requirements:
   - Assigned RAM and disk space
   - Configured partitioning (LVM required)
   - Network settings

### 2. **Configuration Steps**
During installation / post-installation, configure:

####  Partitioning (using LVM)
- Create separate logical volumes for `/`, `/home`, `/swap`, etc. according to project guidelines.

####  User & Group Management
- Create your main user and additional groups.
- Do **not** allow root login via
 SSH.
- Enforce strong password policies through `passwd`, `/etc/login.defs`, and `pam.d`.

#### Sudo Security Policies
- Install `sudo` and configure:
  - TTY requirement  
  - Custom sudo log file  

#### Firewall
- Install and configure either:
  - **UFW** (Debian)
  - **firewalld** (Rocky)

####  Mandatory Access Control
- **AppArmor** (Debian)  
- **SELinux** (Rocky)

####  Services
- Install and configure `SSH` (port 4242).
- Disable root SSH authentication.
- Ensure services persist after reboot.

####  Monitoring Script
- Write a Bash script displaying real-time system info such as:
  - Architecture / kernel
  - LVM usage
  - CPU & RAM usage
  - Network info
  - Active connections
  - Sudo command logs

### ▸ **Debian**
**Pros**
- Extremely stable and widely used in production  
- Simpler and lighter than RHEL-based systems  
- Uses **AppArmor**, easier for beginners  
- Massive package repository

**Cons**
- Slightly older package versions  
- Less enterprise-oriented tooling than Rocky  

### ▸ **Rocky Linux**
**Pros**
- RHEL-compatible, enterprise-grade  
- Uses **SELinux**, extremely powerful  
- More up-to-date in enterprise environments  
- Ideal for understanding corporate infrastructure

**Cons**
- Heavier and more complex  
- SELinux policies can be difficult for beginners  
- Smaller community compared to Debian 

##  Security & Design Choices

### ✔ Partitioning
- LVM used to allow dynamic resizing  
- Separate partitions improved security and stability  
- Swap partition configured according to system memory  

### ✔ User Management
- Main user created with sudo privileges  
- Custom groups created as required  
- Strong password policies enforced (minimum length, expiration, retries)

### ✔ Security Policies
- TTY requirement enabled  
- Custom sudo log file stored in `/var/log/sudo/`  
- Password expiration enforced with `chage`  
- SSH restricted to port **4242**  

### ✔ Firewall: UFW vs firewalld
| Feature | UFW | firewalld |
|--------|-----|-----------|
| Ease of use | Very simple | More advanced |
| Profiles | Basic | Rich zones & services |
| Default OS | Debian | Rocky Linux |
| Recommendation | For beginners | For enterprise setups |

### ✔ Mandatory Access Control: AppArmor vs SELinux
| Feature | AppArmor | SELinux |
|---------|----------|---------|
| Configuration | Easier | Complex |
| Control | Path-based | Label-based |
| Security level | Good | Very high |
| Learning curve | Low | High |

### ✔ Virtualization: VirtualBox vs UTM
| Feature | VirtualBox | UTM |
|---------|------------|-----|
| Supported OS | Windows, Linux, macOS | macOS (Apple Silicon) |
| Performance | Very good | Excellent on M-series CPUs |
| Ease of installation | Very easy | Very easy |
| GPU/Hardware support | Broader | Limited on ARM |
| Recommendation | If not on Apple Silicon | Best option for Apple Silicon |

## Resources
### Official Documentation
- Debian: https://www.debian.org/doc/
- UFW: https://wiki.ubuntu.com/UncomplicatedFirewall

### Tutorials & References
- Linux Fundamentals (The Linux Foundation)  
- DigitalOcean tutorials on SSH, firewalls, and Linux security  

#  Use of AI in This Project

AI (such as ChatGPT) was used **only for assistance**, not for writing scripts or solving the project entirely.  
Specifically, AI helped with:
- Clarifying documentation or man-pages  
- Explaining concepts (e.g., SELinux vs AppArmor)  
- Identifying potential configuration mistakes  

##  Additional Sections (optional)

### Usage Example
```sh
ssh <username>@<ip-address> -p 4242