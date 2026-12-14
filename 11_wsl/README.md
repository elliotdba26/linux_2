# Debian on WSL with Ansible

Steps for installing Debian on Windows (WSL) and setting up Ansible.

## 1. Install WSL and Debian

In Command Prompt or PowerShell (as Administrator), install WSL without a distribution:

```powershell
wsl --install --no-distribution
```

Restart Windows, then install Debian:

```powershell
wsl --install -d Debian
```

Create a username and password when asked. To open Debian later:

```powershell
wsl -d Debian
```

## 2. Install Ansible

Inside Debian:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ansible
ansible --version
```
