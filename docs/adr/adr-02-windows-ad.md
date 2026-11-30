# ADR-03: Bare Metal Windows Server Active Directory Domain Controller  

| Field            | Value                                              |
| ---------------- | -------------------------------------------------- |
| **ADR ID**       | ADR-02                                             |
| **Date**         | 2026-11-30                                         |
| **Status**       | Accepted                                           |
| **Deciders**     | Connor Baird                                       |
| **Related**      | BLD-2026-001                                       |

---

## Context

In many production environments, Windows Active Directory is often used for authentication and user management. This also means that integrating Windows and Linux servers is a vital skill to learn. Whilst my lab does not necessarily require AD, I feel it is an important project to not only learn the Linux (RHEL) side, but also gain some exposure to Windows Server, realmd, and the associated networking concepts needed to  allow a bare-metal AD DC to authenticate a Linux VM housed on my Proxmox host. 

## Decision

**Bare-metal**
The main reason I decided to go down the bare metal route for the AD DC is that I wanted to add complexity. With the AD DC being physically separate from the VMs it is authenticating, the networking (DNS, SSSD, Kerberos, chrony sync) section of the build becomes critical. 

**home.arpa Local Domain**
.home.arpa is an IETF-reserved subdomain that will ensure there are no conflicts. 

## Alternatives Considered

**Windows Server as a VM**
If it was built as a VM, there is a risk of a bridge network making the set up easier - this was a learning exercise after all. 

**.local Local Domain**
When setting hostnames and local domain, there are a few options that came to mind - .local being the main one. .local is reserved to multicast DNS, and is therefore not suitable. This is especially important for AD, as DNS is one of the main contributors to failures and connection issues. 

**FreeIPA or Red Hat IdM** 
Whilst these product could solve the same problem, Active Directory is in the vast majority of UK infrastructure roles. Another reason is learning how Linux and Windows can interact with each other. 

## Consequences 

**Positives**
- AD DC is independent from Proxmox host - updates or outages will not affect the AD DC
- 2-4GB of RAM on the Proxmox host saved 
- Old hardware gets to be re-used rather than disposed of 
**Negatives**
- More electricity use - marginal and acceptable 
- No Snapshots of the DC - system state backup needed.
- Laptop has had battery removed and no UPS at present - risk of power loss causing issues
- Laptop hardware with old processor - performance will be limited
- 180 day evaluation period 

## Risks / Unknowns
- Sudden power loss: AD can typically recover, but dirty shutdown can cause sysvol replication to break. To mitigate - system state backup, with UPS to follow when budget allows. 



