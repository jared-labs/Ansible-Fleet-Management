# Ansible — Fleet Patching and Configuration with Guardrails

> One Ansible control node manages 31 hosts by SSH key, and a web dashboard can trigger patches and reboots only through server-side validation that refuses anything but exactly one safe host.

![Category](https://img.shields.io/badge/category-automation-2F855A?style=flat-square) ![Ansible](https://img.shields.io/badge/Ansible_core-2.19-EE0000?style=flat-square&logo=ansible&logoColor=white) ![Semaphore](https://img.shields.io/badge/Semaphore-2.14-4A5568?style=flat-square) ![Debian](https://img.shields.io/badge/Debian-12-A81D33?style=flat-square&logo=debian&logoColor=white) ![Status](https://img.shields.io/badge/status-production-2F855A?style=flat-square)

## At a Glance

| | |
|---|---|
| **Category** | Automation — fleet management |
| **Stack** | Ansible core 2.19 · Semaphore 2.14 · Debian 12 LXC · Python 3.11 · FastAPI dashboard integration |
| **Scale** | 31 inventory hosts in 6 groups · 17 playbooks · daily patch-status check |
| **Status** | In production since 2026 |
| **Operations guide** | [OPERATIONS.md](./OPERATIONS.md) |

---

## 1 — Overview

With 8 hypervisors and two dozen Linux guests, logging in to each one to patch it stops being an option. I run a dedicated Ansible control node that reaches every managed host with one SSH key, and treat it as the single path for patching, fact gathering, and fleet-wide configuration.

The playbook set grew from four hygiene primitives (check updates, patch, reboot if needed, gather facts) into the tool I use for anything I'd otherwise do by hand more than twice: rolling out node_exporter for Prometheus, pointing rsyslog and service logs at the log pipeline, capping journald, and running the remediation phases from the vulnerability scanner's findings.

Automation that can reboot a hypervisor is also a way to take the whole lab down. The most important part of the design is the set of rules that limit what can be run, and where.

---

## 2 — Architecture

```mermaid
flowchart TD
  DASH["Inventory dashboard<br/>patch · reboot buttons"]:::node --> GUARD["Server-side guardrails<br/>schema · allowlist · audit log"]:::alert
  GUARD -- "one validated host" --> SEM["Semaphore<br/>approved templates"]:::focus
  OP["Operator CLI"]:::node --> ANS
  SEM --> ANS["Ansible control node<br/>LXC · ed25519 key"]:::focus
  ANS -- "SSH · become" --> FLEET
  subgraph FLEET["Managed fleet — 31 hosts"]
    direction LR
    PVE["Hypervisors<br/>8"]:::node
    VM["VMs<br/>12"]:::node
    CT["Containers<br/>6 + control + honeypot"]:::node
    NET["Appliances<br/>3 · no apt"]:::node
  end
  TIMER["Daily patch check"]:::node --> DB[("Inventory DB<br/>pending updates per host")]:::store
  ANS -. "check-updates results" .-> TIMER
  style FLEET fill:#F7FAFC,stroke:#CBD5E0,color:#1A202C
  classDef node  fill:#EDF2F7,stroke:#4A5568,color:#1A202C
  classDef focus fill:#EBF4FF,stroke:#2B6CB0,color:#1A202C,stroke-width:2px
  classDef alert fill:#FFF5F5,stroke:#C53030,color:#1A202C,stroke-width:2px
  classDef store fill:#F0FFF4,stroke:#2F855A,color:#1A202C
```

### 2.1 Inventory groups

| Group | Hosts | Handling |
|-------|:---:|----------|
| `proxmox_hosts` | 8 | Patched one at a time with explicit approval; never rebooted automatically |
| `virtual_machines` | 12 | Standard Linux guests |
| `containers` | 6 | LXC guests |
| `control_host` | 1 | The control node itself, local connection; can be patched, never rebooted by itself |
| `honeypots` | 1 | Patched; no monitoring agent |
| `network_devices` | 3 | Appliances without apt; excluded from patching |
| `node_exporter_targets` | 28 | Composite group for the monitoring-agent rollout |

---

## 3 — Design Decisions

- **Dedicated control container.** Automation credentials live in one small, backed-up place, not on an application server.
- **Group by management model.** Hypervisors, guests, appliances, and the control node itself fail differently. Explicit groups make the safe scope of each operation obvious.
- **Key-based SSH only.** No host passwords in playbooks or inventory; enrollment is an explicit step.
- **One host per change.** Every patch or reboot runs with `--limit` naming exactly one host. Read-only checks can be broad; changes can't.
- **Safe upgrades only.** `patch-all.yml` runs `apt upgrade` in safe mode. No `dist-upgrade`, so a routine patch can't pull in a new kernel series or remove packages.
- **Semaphore for repeatable runs.** Approved playbooks are templates with a fixed playbook and inventory; the only variable is the host.
- **Validate on the server, not in the UI.** The dashboard's buttons are convenience. The API behind them is what decides what's allowed.

---

## 4 — Implementation

### 4.1 Playbook catalog

| Kind | Playbooks |
|------|-----------|
| Hygiene | `check-updates`, `patch-all`, `reboot-if-needed`, `gather-facts`, `force-upgrade-held` |
| Observability | `deploy-node-exporter`, `deploy-rsyslog-cribl`, `deploy-service-logs-cribl`, `cap-journald` |
| Remediation | `vuln-remediation-phase1`, `vuln-remediation-phase2`, plus targeted one-off repair playbooks |
| Application config | Node-RED flow and TAK input deployment |

### 4.2 Dashboard guardrails

The lab's inventory dashboard can trigger a patch, a held-package upgrade, or a reboot through Semaphore. These routes require an authenticated session with the administrator role (operators can only run read-only checks). Before any call to Semaphore, the API:

1. Validates the request body against a typed schema; anything malformed is rejected before infrastructure code runs.
2. Accepts exactly one canonical hostname from the patchable inventory. It rejects `all`, wildcards, lists, Ansible patterns, IP addresses, group names, every hypervisor, network devices, shell metacharacters, and unknown hosts.
3. For reboots, resolves the device record to exactly one inventory host. An ambiguous or display-name-only match is refused.
4. Writes a structured audit event for every attempt, with a stable reason code. Rejected input is never logged verbatim, only its length.

The patchable-host allowlist is regenerated daily by the patch check. If it is more than seven days old, patch and reboot actions fail closed.

### 4.3 Patch visibility

A daily timer runs `check-updates` and records pending updates per host in the inventory database, so the dashboard shows what needs patching without anyone logging in.

---

## 5 — Incidents & Lessons

### 5.1 A reboot button that trusted the browser

A review of the dashboard in August 2026 found its patch, forced-upgrade, reboot, and scan routes were unauthenticated and passed the requested host straight through. A crafted request could have asked for a group, a hypervisor, or `all`. I added authentication with separate operator and administrator roles, then the validation in §4.2, with the rejection rules covered by the dashboard's test suite.

### 5.2 Lessons

- Any automation that can change state needs limits enforced where the change is made, not where it's requested.
- An allowlist that can go stale must fail closed.
- Logging rejected input verbatim turns the audit log into an injection target; log a reason code instead.

---

## 6 — Quirks & Gotchas

| Gotcha | Notes |
|--------|-------|
| Debian 12 LXC SSH | New containers default to `PermitRootLogin prohibit-password` with socket-activated SSH; enable key login and switch to the service unit before enrollment. |
| Host key mismatch after rebuild | `ssh-keygen -R <host>` on the control node. |
| Appliances in inventory | Kept for facts and visibility, but excluded from apt-based playbooks by group. |
| Patching the control node | It can patch itself (local connection) but must never reboot itself mid-run. |
| Semaphore template scope | A template's extra CLI arguments can widen the limit; check the effective limit before launching. |

---

## 7 — What This Demonstrates

- Configuration management across a mixed fleet with a clear inventory model
- Change-safety design: scoped operations, fail-closed allowlists, no automatic hypervisor reboots
- Secure API design for infrastructure actions: schema validation, allowlists, structured audit logging
- Turning vulnerability findings into repeatable remediation playbooks
- Using automation to roll out monitoring and logging consistently

---

**Related:** [OpenVAS-Runbook](https://github.com/jared-labs/OpenVAS-Runbook) · [Proxmox-Cluster](https://github.com/jared-labs/Proxmox-Cluster) · [Cribl-Runbook](https://github.com/jared-labs/Cribl-Runbook)

<sub>Part of the [jared-labs](https://github.com/jared-labs) home lab portfolio · Sanitized for public use · Last updated 2026-12-04</sub>
