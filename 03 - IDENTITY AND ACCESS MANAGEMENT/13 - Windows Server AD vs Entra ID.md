# Windows Server Active Directory vs. Microsoft Entra ID vs. Microsoft Entra Domain Services

[![Watch: AZURE IN TAMIL - IAM PART 1 - ENTRA ID - AZURE ACTIVE DIRECTORY - WINDOWS SERVER AD](https://img.youtube.com/vi/iZtdUIfmXu8/maxresdefault.jpg)](https://youtu.be/iZtdUIfmXu8)

---

## Introduction

**Identity and Access Management (IAM)** is foundational to securing any organization—covering **authentication** (establishing who a user, account, or service principal is) and **authorization / access management** (determining what level of permissions or role-based access they have).

In the video walkthrough, Microsoft's directory and identity capabilities are examined across three distinct approaches—**Windows Server Active Directory Domain Services (AD DS)**, **Microsoft Entra ID** (formerly **Azure Active Directory**), and **Microsoft Entra Domain Services**—alongside core IAM concepts such as identities, service principals / managed identities, role-based access control (RBAC), and multi-factor authentication (MFA: *something you know*, *something you possess/have*, and *something you are*).

* **Choosing the Right Fit:** Organizations have relied on centralized **Active Directory** for over 25 years to govern users, groups, computers, and policies, while modern cloud and hybrid architectures combine **Microsoft Entra ID** for cloud/modern authentication with **Windows Server AD DS** or **Microsoft Entra Domain Services** where traditional directory and legacy protocol capabilities are required.

---

## Comparison: Windows Server AD vs. Entra ID vs. Entra Domain Services

| Aspect | Windows Server Active Directory (AD DS) | Microsoft Entra ID | Microsoft Entra Domain Services |
| :--- | :--- | :--- | :--- |
| **Service & Hosting Model** | Self-managed directory service running on-premises or on virtual machines (such as Azure VMs) | Cloud-based identity and access management service (formerly Azure AD) | Fully managed PaaS offering in Azure providing managed AD DS capabilities |
| **Control & Management Scope** | Full control over domain controllers, OUs, GPOs, trusts, and schema; full operational responsibility for patching, backups, and high availability | Cloud identity, groups, roles, MFA, SSO, and modern cloud authentication/authorization | Microsoft manages underlying domain controller VMs, patching, backups, and availability; supports classic AD DS features with PaaS boundaries |
| **Protocols & Workload Focus** | Traditional **Kerberos**, **NTLM**, **LDAP**, Group Policy, and on-premises/VM domain management | Modern cloud authentication and authorization for cloud apps, SaaS, and Microsoft 365 | Managed **LDAP**, **Kerberos**, **NTLM**, domain join, and Group Policy for legacy/directory-aware cloud workloads |

---

## Key Benefits

* **Windows Server Active Directory:** Gives full administrative control, deep Group Policy and Organizational Unit (OU) management, forest/domain trust support, and full compatibility with traditional directory-dependent servers and workloads.
* **Microsoft Entra
