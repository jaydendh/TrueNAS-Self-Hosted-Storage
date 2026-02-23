# TrueNAS Self-Hosted Storage Server

## Project Overview

Self-hosted **TrueNAS** storage server deployed on **Proxmox** providing centralized file storage with user account management, specialized Access Control Lists (ACLs), and secure file sharing across the home lab environment.

---

## Architecture

```
┌─────────────────────────────────┐
│         Proxmox VE Node         │
│                                 │
│  ┌───────────────────────────┐  │
│  │     TrueNAS VM            │  │
│  │                           │  │
│  │  ┌─────────┐ ┌─────────┐ │  │
│  │  │  ZFS    │ │  SMB/   │ │  │
│  │  │  Pool   │ │  NFS    │ │  │
│  │  └─────────┘ └─────────┘ │  │
│  │                           │  │
│  │  ┌─────────┐ ┌─────────┐ │  │
│  │  │  User   │ │  ACL    │ │  │
│  │  │ Accounts│ │ Policies│ │  │
│  │  └─────────┘ └─────────┘ │  │
│  └───────────────────────────┘  │
│                                 │
└─────────────────────────────────┘
        │           │
        ▼           ▼
   Lab VMs     Personal Devices
```

---

## Features

| Feature | Description |
|---------|-------------|
| Centralized Storage | ZFS-based storage pool for all lab and personal data |
| User Accounts | Individual accounts with role-based access |
| ACLs | Specialized Access Control Lists per dataset and share |
| SMB Shares | Windows-compatible file sharing across the network |
| Data Protection | ZFS snapshots and scrubbing for data integrity |
| Virtualized | Runs as a VM on Proxmox with passthrough storage |

---

## User Account & ACL Configuration

### User Structure
- Individual user accounts created for each lab purpose
- Group-based permissions for shared resources
- Separate admin and standard user roles

### ACL Implementation

| Dataset | Access | ACL Policy |
|---------|--------|-----------|
| `/mnt/pool/shared` | All users | Read/Write |
| `/mnt/pool/admin` | Admin group only | Full Control |
| `/mnt/pool/backups` | Backup service account | Write only, no delete |
| `/mnt/pool/media` | Media group | Read only |
| `/mnt/pool/projects` | Project group | Read/Write, no execute |

### ACL Principles Applied
- **Least Privilege** - Users only get the minimum access required
- **Group-Based** - Permissions assigned to groups, users added to groups
- **No Inheritance Override** - Child datasets inherit parent ACLs unless explicitly overridden
- **Deny-First** - Explicit deny rules take precedence

---

## Storage Configuration

| Component | Details |
|-----------|---------|
| Platform | TrueNAS (VM on Proxmox) |
| Filesystem | ZFS |
| Redundancy | Mirrored vdevs |
| Snapshots | Automated daily snapshots |
| Scrub Schedule | Weekly ZFS scrubs for integrity |
| Sharing | SMB for Windows/macOS, NFS for Linux VMs |

---

## Security Considerations

- **ACL Enforcement** - Granular file-level permissions beyond standard UNIX
- **User Isolation** - Users cannot access other users' datasets
- **Snapshot Protection** - Snapshots prevent accidental or malicious data loss
- **No Public Exposure** - Storage accessible only on internal lab network
- **Audit Logging** - File access logging for security monitoring
- **Encrypted Transport** - SMB signing enabled for data in transit

---

## Skills Demonstrated

- Network Attached Storage (NAS) deployment and administration
- ZFS filesystem management (pools, datasets, snapshots, scrubs)
- Access Control List (ACL) design and implementation
- User and group account management
- Virtualization (Proxmox VM deployment with storage passthrough)
- Least-privilege access model design
- SMB/NFS file sharing configuration
