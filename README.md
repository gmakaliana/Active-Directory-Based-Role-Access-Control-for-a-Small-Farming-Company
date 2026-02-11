# Active Directory–Based Role Access Control for a Small Farming Company

## 📌 Project Overview

This project demonstrates the design and implementation of **role-based access control using Microsoft Active Directory** for a small farming company.  
The project migrates an environment from a **workgroup-based model** to a **centralized Active Directory domain**, providing enterprise-style authentication, authorization, and file access management.
The implementation is designed as a **home lab / learning environment**, but follows **real-world system administration best practices**.

## System Architecture

### Domain Design

- **Domain Name:** `farm.local`
- **Domain Controller:** Windows Server 2016 Standard
- **Directory Service:** Active Directory Domain Services (AD DS)
- **Name Resolution:** DNS integrated with AD
  
### Organizational Units (OUs)

farm.local
│
├── Management
├── Finance
├── Operations
├── Computers
└── Groups

## Hardware & Software Environment

### Server (Domain Controller)

- **CPU:** Intel Core i3-2120 @ 3.30GHz
- **RAM:** 4 GB
- **Storage:** 223 GB
- **OS:** Windows Server 2016 Standard (Desktop Experience)

Note: This hardware is suitable for **learning and lab purposes**, not production use.

### Client Machines

- ** Laptop 1: Domain-joined client used for multi-user authentication and access testing across Management, Finance, and Operations accounts.
- 
## 👥 Users & Groups

### Domain Users

| User | Department |
|----|-----------|
| M1 | Management |
| F1 | Finance |
| OP1 | Operations |

### Security Groups (Authorization Layer)

| Group Name | Purpose |
|---------|--------|
| MGMT_Group | Management access control |
| FINANCE_Group | Finance access control |
| OPS_Group | Operations access control |

> Permissions are assigned to **groups**, not individual users (industry best practice).
> 
## File Shares & Access Rules

### Shared Folders (Hosted on the Server)

| Share Path | Access Rules |
|----------|-------------|
| `\\DC\ManagementDocs` | MGMT: Full, FINANCE: Read |
| `\\DC\FinanceReports` | FINANCE: Full, MGMT: Read |
| `\\DC\OperationsData` | OPS: Full, MGMT: Read, FINANCE: Read |

### Permission Model

- **Share Permissions:** Used for broad access control
- **NTFS Permissions:** Used for enforced security
- **No local users or workstation-based sharing**

## Authentication & Authorization Testing

All authentication tests were performed from **Laptop 1**, logging in with different domain users.

| From | To | Result |
|----|----|-------|
| Management | Finance | ✅ Allowed |
| Finance | Management | ✅ Allowed |
| Management | Operations | ✅ Allowed (Read) |
| Finance | Operations | ✅ Allowed (Read) |
| Operations | Management | ❌ Denied |
| Operations | Finance | ❌ Denied |

This confirms **centralized, role-based access control** using Active Directory.

## Workgroup vs Active Directory

### Before (Workgroup)
- Local users on each machine
- Repeated user accounts
- Manual permission management
- No centralized authentication
- Poor scalability

### After (Active Directory)
- Centralized domain users
- Single account per user
- Group-based permissions
- Domain authentication
- Enterprise-ready and scalable

## Skills Demonstrated

This project demonstrates practical skills in:

- Windows Server installation
- Active Directory Domain Services (AD DS)
- DNS configuration
- Organizational Unit (OU) design
- Security group design
- NTFS and share permissions
- Domain authentication
- Migration from workgroup to Active Directory
- Troubleshooting and documentation

## Limitations
- Single client machine used for testing due to hardware failure
- Lab environment only (non-production)
- No redundancy or backup domain controller implemented

## Future Improvements
- Group Policy Objects (GPOs)
- Folder redirection and roaming profiles
- Password and account lockout policies
- Backup domain controller
- Active Directory diagrams (Visio / draw.io)
  
##  Conclusion
This project converts a basic workgroup setup into a **centrally managed Active Directory environment**, reflecting real-world enterprise IT practices and providing a strong foundation for system administration roles.
