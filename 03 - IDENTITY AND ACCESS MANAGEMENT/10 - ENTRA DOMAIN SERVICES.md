# Microsoft Entra Domain Services

[![Watch: Mastering Microsoft Azure - Entra Domain Services - Part 1](https://img.youtube.com/vi/42nqSHPUDVM/maxresdefault.jpg)](https://youtu.be/42nqSHPUDVM)

[![Watch: Mastering Microsoft Azure - Entra Domain Services - Part 2](https://img.youtube.com/vi/JghH7g8_grk/maxresdefault.jpg)](https://youtu.be/JghH7g8_grk)
---

## Introduction

**Microsoft Entra Domain Services** (formerly known as **Azure Active Directory Domain Services**) is a fully managed, Platform-as-a-Service (PaaS) directory offering in Azure that provides traditional **Active Directory Domain Services (AD DS)** capabilities—such as **domain join**, **Group Policy**, **LDAP**, **Kerberos**, and **NTLM** authentication—without requiring you to deploy, patch, or manage your own domain controller virtual machines.

When you provision a managed domain in Azure, Microsoft deploys and manages a pair of domain controllers (a replica set) inside your chosen Azure Virtual Network and subnet, synchronizing users, groups, and credentials from **Microsoft Entra ID**. While it bridges legacy workloads that depend on classic directory protocols, it supplements—rather than replaces—Microsoft Entra ID for modern cloud authentication.

* **Important Trade-Offs to Note:** Microsoft does not expose direct administrative access to the underlying domain controller VMs, and certain features—such as full Enterprise/Schema Admin rights, custom schema extensions on base computer objects, or direct changes to the managed virtual network/DNS settings after deployment—are restricted compared to self-managed Windows Server AD DS on VMs or on-premises.
