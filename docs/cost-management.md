# Azure Cost Management Guide

## How to Protect Your Free Credits

Azure free accounts have $200 in credits (30 days) or $100 for students (12 months).
Running VMs 24/7 will drain these quickly. Here's how to manage costs.

---

## Always Stop VMs When Not in Use

### The Right Way — Azure Portal
1. Go to Virtual machines
2. Click your VM name
3. Click Stop at the top
4. Click OK
5. Wait for status: Stopped (deallocated)

### The WRONG Way — Closing RDP Window
Closing the Remote Desktop window does NOT stop the VM.
The VM keeps running and consuming credits.

### VM States Explained

| State | Running | Charged for compute | Charged for disk |
|---|---|---|---|
| Running | Yes | Yes | Yes |
| Stopped (OS shutdown) | No | YES — still charged | Yes |
| Stopped (deallocated) | No | No | Yes (minimal) |
| Deleted | No | No | No |

**Always use Stopped (deallocated) — NOT just OS shutdown.**

---

## Our Lab Cost Choices

| Choice | Why |
|---|---|
| Standard_B1s VM size | Cheapest available — 1 vCPU, 1 GB RAM — ~$8/month if running 24/7 |
| Standard HDD disk | ~$2/month vs ~$20/month for Premium SSD |
| LRS storage | ~$0.018/GB vs GRS at ~$0.036/GB |
| Standard backup | Daily only — cheaper than Enhanced hourly |
| Canada Central region | Closest to Ontario — no data transfer cost |
| Stop VMs when done | Saves 80-90% of compute costs |

---

## Monitor Your Spending

Go to: Azure Portal → Cost Management + Billing → Cost analysis

Set up a budget alert:
1. Cost Management → Budgets → + Add
2. Amount: $50 (or whatever threshold you want)
3. Alert at: 80% and 100%
4. Email: your email address

This sends you an email if you're approaching your budget.

---

## What Each Resource Costs (Approximate)

| Resource | Cost when running | Cost when stopped |
|---|---|---|
| Standard_B1s VM | ~$0.011/hour | ~$0.001/hour (disk only) |
| Standard HDD 30 GB | ~$0.003/hour | Same — disk always charged |
| Public IP | ~$0.004/hour | ~$0.003/hour |
| LRS Storage 10 GB | ~$0.001/hour | Same |
| Recovery Services Vault | Free | Free |
| Backup storage | ~$0.02/GB/month | Same |

---

## Clean Up When Done with the Lab

When you no longer need the lab, delete the entire Resource Group:

1. Go to Resource groups
2. Click LabCorp
3. Click Delete resource group
4. Type LabCorp to confirm
5. Click Delete

This deletes ALL resources at once and stops all charges immediately.

**Warning: This is irreversible. Only do this when completely done.**
