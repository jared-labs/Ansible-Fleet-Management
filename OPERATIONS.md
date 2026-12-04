# Ansible Fleet Management — Operations Guide

> Build the Ansible control node, enroll hosts, run single-host patching safely, and expose approved playbooks through Semaphore.

![Category](https://img.shields.io/badge/category-automation-2F855A?style=flat-square) ![Ansible](https://img.shields.io/badge/Ansible_core-2.19-EE0000?style=flat-square&logo=ansible&logoColor=white) ![Semaphore](https://img.shields.io/badge/Semaphore-2.14-4A5568?style=flat-square) ![Debian](https://img.shields.io/badge/Debian-12-A81D33?style=flat-square&logo=debian&logoColor=white) ![Status](https://img.shields.io/badge/status-production-2F855A?style=flat-square)

## At a Glance

| | |
|---|---|
| **Control node** | `CTANSIBLE01` · unprivileged LXC · 2 vCPU / 1 GB / 8 GB |
| **Software** | Debian 12 · Python 3.11 · Ansible core 2.19 · Semaphore 2.14 |
| **Layout** | `/opt/ansible/` → `ansible.cfg`, `inventory/hosts.yml`, `playbooks/` |
| **Log** | `/var/log/ansible.log` |
| **Auth to fleet** | ed25519 key from the control node; `become` via sudo |
| **Semaphore UI** | `http://<ctansible01-ip>:3000` |

---

## Prerequisites

- [ ] Proxmox host with available resources for an LXC container
- [ ] Debian 12 CT template available
- [ ] Network connectivity to all managed hosts (SSH port 22)
- [ ] Password manager for storing control-node credentials

---

## 1 — Create the LXC Container

From the Proxmox web UI or CLI:

```bash
pct create <VMID> local:vztmpl/debian-12-standard_12.x_amd64.tar.zst \
  --hostname CTANSIBLE01 \
  --memory 1024 \
  --cores 2 \
  --net0 name=eth0,bridge=vmbr0,ip=dhcp \
  --storage local-lvm \
  --rootfs local-lvm:8 \
  --unprivileged 1

pct start <VMID>
```

---

## 2 — Base OS Prep

```bash
apt update && apt upgrade -y
apt install -y python3 python3-pip python3-venv openssh-client curl vim
```

### 2.1 Fix SSH for root access (Debian 12 LXC)

Fresh Debian 12 LXC containers have `PermitRootLogin prohibit-password` and socket-activated SSH:

```bash
echo "PermitRootLogin yes" > /etc/ssh/sshd_config.d/permit_root.conf
systemctl mask ssh.socket
systemctl enable ssh
systemctl restart ssh
```

---

## 3 — Install Ansible

```bash
apt install -y ansible

ansible --version
```

Expected: Ansible core 2.x with Python 3.11.

---

## 4 — Directory Structure

Create the Ansible home:

```bash
mkdir -p /opt/ansible/{inventory,playbooks,roles}
```

### 4.1 ansible.cfg

```bash
cat > /opt/ansible/ansible.cfg << 'EOF'
[defaults]
inventory = /opt/ansible/inventory/hosts.yml
host_key_checking = False
log_path = /var/log/ansible.log
retry_files_enabled = False
gathering = smart

[privilege_escalation]
become = True
become_method = sudo
become_user = root
EOF
```

### 4.2 Inventory file

```bash
cat > /opt/ansible/inventory/hosts.yml << 'EOF'
all:
  children:
    proxmox_hosts:          # hypervisors: patch one at a time, never auto-reboot
      hosts:
        pve01: { ansible_host: <pve01-ip> }
        pve02: { ansible_host: <pve02-ip> }
        # ... one entry per node
    virtual_machines:
      hosts:
        vmvuln01: { ansible_host: <vmvuln01-ip> }
        # ... one entry per VM
    containers:
      hosts:
        ctdiscovery01: { ansible_host: <ctdiscovery01-ip> }
    control_host:           # the control node itself (local connection)
      hosts:
        ctansible01: { ansible_connection: local }
    honeypots:
      hosts:
        cthoney01: { ansible_host: <cthoney01-ip> }
    network_devices:        # appliances: excluded from apt-based playbooks
      hosts:
        nas01: { ansible_host: <nas01-ip> }
    node_exporter_targets:  # monitoring-agent rollout target
      children:
        proxmox_hosts:
        virtual_machines:
        containers:
        control_host:
EOF
```

---

## 5 — SSH Key Generation & Enrollment

### 5.1 Generate the control node key

```bash
ssh-keygen -t ed25519 -C "ansible@ctansible01" -f /root/.ssh/id_ed25519 -N ""
```

### 5.2 Distribute the key to managed hosts

For each host that accepts SSH key auth:

```bash
ssh-copy-id -o StrictHostKeyChecking=no root@<HOST_IP>
```

### 5.3 Test connectivity

```bash
cd /opt/ansible
ansible all -m ping --one-line
```

Expected: `hostname | SUCCESS => {"ping": "pong"}`

---

## 6 — Core Playbooks

### 6.1 check-updates.yml (read-only, always safe)

```yaml
---
- name: Check available package updates
  hosts: all:!network_devices
  become: true
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: List upgradable packages
      command: apt list --upgradable
      register: updates
      changed_when: false

    - name: Show available updates
      debug:
        msg: "{{ updates.stdout_lines }}"
```

### 6.2 patch-all.yml (applies updates)

```yaml
---
- name: Apply safe package updates
  hosts: all:!network_devices
  become: true
  serial: 5
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes

    - name: Upgrade packages (safe)
      apt:
        upgrade: safe
      register: upgrade_result

    - name: Remove unused packages
      apt:
        autoremove: yes

    - name: Show upgrade result
      debug:
        msg: "{{ upgrade_result.stdout_lines | default(['No changes']) }}"
```

### 6.3 reboot-if-needed.yml

```yaml
---
- name: Reboot hosts that require it
  hosts: all:!network_devices
  become: true
  serial: 1
  tasks:
    - name: Check if reboot is required
      stat:
        path: /var/run/reboot-required
      register: reboot_file

    - name: Reboot if required
      reboot:
        msg: "Ansible reboot - kernel/package update"
        reboot_timeout: 300
      when: reboot_file.stat.exists
```

### 6.4 gather-facts.yml (read-only)

```yaml
---
- name: Gather system facts
  hosts: all:!network_devices
  become: true
  tasks:
    - name: Display key facts
      debug:
        msg: |
          Hostname: {{ ansible_hostname }}
          OS: {{ ansible_distribution }} {{ ansible_distribution_version }}
          Kernel: {{ ansible_kernel }}
          RAM: {{ ansible_memtotal_mb }} MB
          Uptime: {{ ansible_uptime_seconds | int // 3600 }} hours
```

---

## 7 — Running Playbooks

All commands run from `/opt/ansible` on the control node:

```bash
cd /opt/ansible

ansible-playbook playbooks/check-updates.yml --limit vmvuln01

ansible-playbook playbooks/patch-all.yml --limit vmvuln01

ansible-playbook playbooks/check-updates.yml --limit vmvuln01

ansible-playbook playbooks/reboot-if-needed.yml --limit vmvuln01

ansible-playbook playbooks/gather-facts.yml --limit proxmox_hosts
```

### 7.1 Ad-hoc commands

```bash
ansible all -m shell -a 'uptime' --one-line

ansible proxmox_hosts -m shell -a 'pveversion'

ansible vmvuln01 -m shell -a 'df -h'
```

---

## 8 — Install Semaphore (Web UI for Ansible)

### 8.1 Install

```bash
wget https://github.com/semaphoreui/semaphore/releases/download/v2.14.8/semaphore_2.14.8_linux_amd64.deb
dpkg -i semaphore_*.deb
```

### 8.2 Configure

```bash
semaphore setup
```

### 8.3 Systemd service

```bash
cat > /etc/systemd/system/semaphore.service << 'EOF'
[Unit]
Description=Semaphore Ansible UI
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/semaphore server --config /opt/semaphore/config.json
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now semaphore
```

### 8.4 Access

- URL: `http://<ctansible01-ip>:3000`
- Login: the admin account created during setup (password in the password manager)

---

## 9 — Adding New Hosts

1. Edit inventory:
   ```bash
   vim /opt/ansible/inventory/hosts.yml
   ```

2. Copy SSH key to the new host:
   ```bash
   ssh-copy-id -o StrictHostKeyChecking=no root@<NEW_IP>
   ```

3. Test connectivity:
   ```bash
   ansible <new_host> -m ping
   ```

4. (Optional) Add to Semaphore inventory if using the web UI.

---

## 10 — Post-Setup

- [ ] Store control-node root credentials in password manager
- [ ] Enroll all Linux VMs and containers
- [ ] Test `check-updates.yml` against all groups
- [ ] Add control node to Proxmox backup schedule
- [ ] Configure Semaphore templates for common playbooks
- [ ] Add to OpenVAS scan targets

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `UNREACHABLE` on a host | SSH key not enrolled or host down | `ssh-copy-id root@<IP>`, verify host is up |
| `Permission denied (publickey)` | Host doesn't allow key auth | Check `/etc/ssh/sshd_config` for `PubkeyAuthentication yes` |
| Playbook hangs on reboot | Reboot timeout too short or host didn't come back | Check VM in Proxmox console, increase `reboot_timeout` |
| `sudo: a password is required` | Target requires sudo password | Add `--ask-become-pass` or configure passwordless sudo |
| Host key mismatch warning | Container was rebuilt | `ssh-keygen -R <IP>` on the control node |
| Semaphore can't find playbook | Playbook path not configured in template | Update the repository path in Semaphore settings |

---

## Quick Reference

```bash
cd /opt/ansible && ansible all -m ping --one-line

ansible-playbook playbooks/check-updates.yml

ansible-playbook playbooks/patch-all.yml --limit <host>

ansible vmvuln01 -m shell -a 'systemctl status docker --no-pager'

ansible-inventory --list --yaml

systemctl status semaphore
```

---

## Safety Rules

> [!WARNING]
> Patching and reboots always run with `--limit <one host>`. Never `all`, a group, or a pattern.

- Never `dist-upgrade` or `full-upgrade`; `patch-all.yml` runs a safe `apt upgrade` only.
- Hypervisors are patched one at a time and never rebooted automatically.
- `network_devices` (NAS, appliances) are excluded from apt-based playbooks.
- Run `check-updates.yml` before and after every patch.
- Snapshot important VMs before patching them.

---

**Related:** [README](./README.md) · [OpenVAS-Runbook](https://github.com/jared-labs/OpenVAS-Runbook) · [Proxmox-Cluster](https://github.com/jared-labs/Proxmox-Cluster)

<sub>Part of the [jared-labs](https://github.com/jared-labs) home lab portfolio · Sanitized for public use · Last updated 2026-12-04</sub>
