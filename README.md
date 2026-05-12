# Azure Cloud Infrastructure & Disaster Recovery Lab ☁️

Enterprise Azure IaaS simulation — secure Virtual Network, Windows Server deployment protected by Network Security Groups, and full disaster recovery using Azure Backup with a Recovery Services Vault.

---

## 🖥️ Lab Environment

| Component | Details |
|---|---|
| Platform | Microsoft Azure |
| Region | Canada Central |
| Resource Group | LabCorp |
| Connection Method | RDP (Remote Desktop Protocol) from macOS |
| Host Machine | MacBook Air (Apple Silicon) |

---

## 🏗️ Infrastructure Built

| Resource | Name | Configuration |
|---|---|---|
| Virtual Network | LabCorp-VNet | 10.1.0.0/16 |
| Subnet | LabCorp-Subnet | 10.1.0.0/24 (256 addresses) |
| Network Security Group | LabCorp-NSG | Allow RDP (3389), Deny all others |
| Windows Server VM | LabCorp-WinServer | Windows Server 2025 Datacenter Azure Edition |
| Recovery Services Vault | LabCorp-Vault | Azure Backup vault |
| Backup Policy | LabCorp-BackupPolicy | Daily/Weekly/Monthly retention |
| Storage Account | labcorpstorage101 | LRS — restore staging |
| Restored VM | LabCorp-WinServer-Restored | Disaster recovery simulation |

---

## ✅ What I Did

### 1. Virtual Network & Subnet
- Created VNet with address space `10.1.0.0/16`
- Configured subnet `10.1.0.0/24` for VM placement
- Tagged all resources for project tracking

### 2. Network Security Group
- Created Allow-RDP rule (port 3389, priority 100)
- Created Deny-All-Inbound rule (priority 200)
- Applied least-privilege security model

### 3. Windows Server VM Deployment
- Deployed Windows Server 2025 Datacenter Azure Edition
- Connected NSG for traffic control
- Connected via RDP from Mac using Microsoft Remote Desktop

### 4. Azure Backup Configuration
- Created Recovery Services Vault
- Configured backup policy:
  - Daily at 2:00 AM — retained 30 days
  - Weekly on Sunday — retained 12 weeks
  - Monthly first Sunday — retained 12 months
- Ran first manual backup successfully

### 5. Disaster Recovery Restore
- Simulated full VM failure scenario
- Restored VM from backup to new VM (LabCorp-WinServer-Restored)
- Achieved RTO of under 10 minutes
- RPO of 24 hours with daily backup policy

---

## 📸 Screenshots

### Virtual Network Created
![VNet](screenshots/01-vnet-created.png)

### NSG Rules Configured
![NSG Rules](screenshots/02-nsg-rules.png)

### Windows Server VM Running
![VM Running](screenshots/03-vm-running.png)

### RDP Connection from Mac
![RDP](screenshots/04-rdp-connected.png)

### Recovery Services Vault
![Vault](screenshots/05-recovery-vault.png)

### Backup Policy
![Backup Policy](screenshots/06-backup-policy.png)

### Backup Completed
![Backup Complete](screenshots/07-backup-completed.png)

### Restore Job Completed
![Restore Complete](screenshots/08-restore-completed.png)

### Both VMs in Azure
![Both VMs](screenshots/09-both-vms.png)

---

## 🔑 Key Concepts Learned

| Concept | Description |
|---|---|
| **VNet** | Private network in Azure — like a corporate LAN in the cloud |
| **Subnet** | Subdivision of VNet for traffic segmentation |
| **NSG** | Azure firewall — controls traffic with priority-based rules |
| **RDP / Port 3389** | Remote Desktop Protocol — how Windows servers are managed remotely |
| **Recovery Services Vault** | Secure storage for Azure Backup data |
| **RTO** | Recovery Time Objective — how long to restore (~10 min in our lab) |
| **RPO** | Recovery Point Objective — max data loss (24 hours with daily backup) |
| **LRS** | Locally Redundant Storage — 3 copies, same datacenter, lowest cost |

---

## 💡 NSG Rules Explained

| Rule Name | Port | Action | Priority | Purpose |
|---|---|---|---|---|
| Allow-RDP | 3389 | Allow | 100 | Enable remote desktop access |
| Deny-All-Inbound | * | Deny | 200 | Block all other inbound traffic |

Lower priority number = processed first. RDP (100) checked before Deny-All (200).

---

## 💰 Cost Management

| Action | Why |
|---|---|
| Used Standard_B1s VM size | Cheapest compute option — 1 vCPU, 1 GB RAM |
| Used Standard HDD disk | Lower cost than Premium SSD for lab |
| Used LRS storage | Cheapest redundancy option |
| Stopped VMs when not in use | Deallocated = no compute charges |
| Used Standard backup policy | Once daily sufficient for lab |

---

## 🎯 RTO/RPO Achieved

| Metric | Value | How |
|---|---|---|
| **RTO (Recovery Time)** | ~10 minutes | Time from clicking Restore to VM ready |
| **RPO (Data Loss)** | Max 24 hours | Daily backup at 2 AM |

---

## 📄 Documentation

| File | Description |
|---|---|
| [docs/azure-cloud-lab-guide.docx](docs/azure-cloud-lab-guide.docx) | Complete step-by-step setup guide |
| [docs/nsg-rules.md](docs/nsg-rules.md) | NSG configuration and port reference |
| [docs/backup-policy.md](docs/backup-policy.md) | Backup policy and disaster recovery guide |
| [docs/cost-management.md](docs/cost-management.md) | Tips for managing Azure free credits |

---

