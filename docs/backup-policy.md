# Azure Backup Policy & Disaster Recovery Guide

## Backup Policy: LabCorp-BackupPolicy

### Configuration

| Setting | Value | Meaning |
|---|---|---|
| Backup subtype | Standard | Once daily |
| Schedule | Daily at 2:00 AM | Runs automatically every night |
| Timezone | Eastern Time (Canada) | Local scheduling |
| Daily retention | 30 days | Restore from any day in last month |
| Weekly retention | 12 weeks (Sunday) | Restore from any week in last 3 months |
| Monthly retention | 12 months (1st Sunday) | Restore from any month in last year |
| Consistency type | Application/file-system consistent | Full application-aware backup |

---

## RTO and RPO Explained

### RTO — Recovery Time Objective
**How long it takes to restore service after a failure.**

In our lab: ~10 minutes from clicking Restore to VM being ready.

In production targets:
- Critical systems: < 1 hour
- Standard systems: < 4 hours
- Non-critical: < 24 hours

### RPO — Recovery Point Objective
**How much data you can afford to lose.**

In our lab: Maximum 24 hours (daily backup at 2 AM).
- If server fails at 11 PM, you lose up to 21 hours of data
- If server fails at 3 AM (right after backup), you lose almost nothing

In production targets:
- Financial systems: < 1 hour (use Enhanced backup with hourly snapshots)
- Standard systems: < 24 hours (Standard daily backup — like our lab)
- Archives: < 1 week

---

## Standard vs Enhanced Backup

| Feature | Standard | Enhanced |
|---|---|---|
| Backup frequency | Once daily | Multiple times per day (hourly) |
| RPO | 24 hours | As low as 1 hour |
| Cost | Lower | Higher |
| Use case | Most workloads, our lab | SQL databases, domain controllers |

---

## Restore Types in Azure Backup

| Restore Type | What it does | When to use |
|---|---|---|
| Create new VM | Restores to a completely new VM | Server crashed, need new copy |
| Replace existing VM | Overwrites the current VM's disks | Corrupted files, ransomware |
| Restore files | Restore specific files from backup | Accidentally deleted a file |

---

## Disaster Recovery Simulation — What We Did

### Scenario
> "LabCorp-WinServer crashed and is unresponsive. Restore immediately."

### Steps Taken
1. Navigated to Recovery Services Vault → LabCorp-Vault
2. Selected Backup items → Azure Virtual Machine → LabCorp-WinServer
3. Clicked Restore VM
4. Selected most recent restore point
5. Restore type: Create new virtual machine
6. New VM name: LabCorp-WinServer-Restored
7. Staging location: labcorpstorage101 (Azure Blob Storage, LRS)
8. Clicked Restore
9. Monitored Backup Jobs until Completed

### Results
- **RTO achieved**: ~10 minutes
- **RPO**: 24 hours (daily backup policy)
- **Outcome**: Fully functional VM restored to same VNet/Subnet

---

## Storage Redundancy Options

| Type | Copies | Where | Cost | Use for |
|---|---|---|---|---|
| LRS | 3 | Same datacenter | Lowest | Lab, staging, dev |
| ZRS | 3 | Different zones, same region | Medium | Production apps |
| GRS | 6 | Two different regions | Higher | Disaster recovery |
| GZRS | 6 | Zones + regions | Highest | Mission critical |

We used **LRS** for our staging storage account — lowest cost, sufficient for lab.