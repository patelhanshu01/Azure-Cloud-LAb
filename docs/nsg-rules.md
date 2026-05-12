# Network Security Group (NSG) Rules

## What is an NSG?

A Network Security Group acts as a virtual firewall in Azure. It controls inbound and outbound network traffic to Azure resources using security rules.

Think of it as a security guard checking IDs at the door — only approved traffic gets through.

---

## Our NSG Configuration: LabCorp-NSG

### Inbound Security Rules

| Priority | Name | Port | Protocol | Source | Action | Purpose |
|---|---|---|---|---|---|---|
| 100 | Allow-RDP | 3389 | TCP | Any | Allow | Remote Desktop access |
| 200 | Deny-All-Inbound | * | Any | Any | Deny | Block everything else |

### How Priority Works

Lower number = processed first.

```
Traffic arrives at VM
       ↓
Check rule priority 100 (Allow-RDP)
  → Is it port 3389? YES → Allow, stop processing
  → Is it port 3389? NO  → Continue to next rule
       ↓
Check rule priority 200 (Deny-All)
  → Deny all traffic, stop processing
```

---

## Common Ports Reference

| Port | Protocol | Used For | Allow in NSG? |
|---|---|---|---|
| 3389 | RDP | Remote Desktop — Windows server management | Yes (our lab) |
| 22 | SSH | Remote access to Linux servers | Yes (for Linux VMs) |
| 80 | HTTP | Web traffic unencrypted | Only for web servers |
| 443 | HTTPS | Web traffic encrypted | Only for web servers |
| 53 | DNS | Domain name resolution | Usually internal only |
| 67/68 | DHCP | IP address assignment | Usually internal only |
| 389 | LDAP | Active Directory | Internal only |
| 445 | SMB | Windows file sharing | Internal only |

---

## Security Best Practices

1. **Least privilege** — only open ports you absolutely need
2. **Specific source IPs** — in production, restrict RDP to your office IP only
3. **Use Bastion** — Azure Bastion is more secure than direct RDP for production
4. **Monitor NSG logs** — use NSG Flow Logs to track who is connecting
5. **Regular audit** — review rules quarterly and remove unused ones

---

## Production vs Lab Comparison

| Setting | Our Lab | Production Best Practice |
|---|---|---|
| RDP source | Any IP | Only specific corporate IP |
| RDP open | Yes | Use Azure Bastion instead |
| Management port | 3389 | Use Just-In-Time VM access |
| Monitoring | None | Enable NSG Flow Logs |
