# Microsoft Entra ID: Entra Connect Sync vs. Entra Cloud Sync

[![Watch: Mastering Microsoft Entra ID In Tamil - Entra Connect and Cloud Sync](https://img.youtube.com/vi/sTW2GFLmtBY/maxresdefault.jpg)](https://youtu.be/sTW2GFLmtBY)

---

## Introduction

**Microsoft Entra Connect Sync** (formerly **Azure AD Connect**) and **Microsoft Entra Cloud Sync** are hybrid identity synchronization solutions used to synchronize users, groups, devices, and credentials between on-premises **Active Directory Domain Services (AD DS)** and **Microsoft Entra ID** (formerly Azure Active Directory).

In the video walkthrough, both approaches are compared and demonstrated:
* **Microsoft Entra Connect Sync:** Installed on a Windows server (domain controller or member server) with a heavier footprint and a local SQL Server Express database (or external SQL Server), supporting both **Express settings** and **Custom settings**, **Password Hash Synchronization (PHS)**, and **Microsoft Entra hybrid join** configuration.
* **Microsoft Entra Cloud Sync:** Uses a lightweight **Microsoft Entra Provisioning Agent** without needing a local database for the sync engine itself, making it well-suited for scenarios such as multiple disconnected Active Directory forests, lightweight deployment, and high availability via multiple active agents.

* **Credentials & Permissions:** During setup, Entra ID requires a **Hybrid Identity Administrator** or **Global Administrator** account, while on-premises setup uses an **Enterprise Administrator** account in Entra Connect Sync (or a **Domain Administrator** / Group Managed Service Account setup for Cloud Sync). Enabling **Microsoft Entra hybrid join** can also require Enterprise Admin / Service Connection Point (SCP) configuration.

---

## Comparison: Entra Connect Sync vs. Entra Cloud Sync

| Aspect | Microsoft Entra Connect Sync | Microsoft Entra Cloud Sync |
| :--- | :--- | :--- |
| **Deployment Footprint** | Heavier installation on a Windows server; uses a local database (such as SQL Server Express) or an existing SQL Server instance | Lightweight **Microsoft Entra Provisioning Agent** installed on a server; orchestration and configuration are managed in the cloud |
| **Multi-Forest & Topology Fit** | Supports single-forest and multi-forest/child-domain environments; supports Express and Custom setups (such as OU/child-domain filtering, custom SQL, or custom service accounts) | Well-suited for multiple **disconnected** on-premises AD forests, single/multi-forest setups, and environments alongside an existing Entra Connect installation |
| **High Availability & Sync Cycle** | Runs sync cycles (typically every **30 minutes** by default, adjustable via command) | Supports installing multiple active provisioning agents for high availability; cloud-driven provisioning |

---

## Key Benefits

* **Unified Hybrid Identities:** Brings on-premises Active Directory users, groups, and devices into **Microsoft Entra ID** so users can sign in to cloud resources with their organizational identities.
* **Flexible Deployment Models:** Choose **Entra Connect Sync** for classic on-premises engine control and custom/Express configuration options, or **Entra Cloud Sync** for a lightweight agent and multiple disconnected forests.
* **Credential & Password Sync Support:** Supports **Password Hash Synchronization** so equivalent password hash values are stored in Entra ID for cloud sign-in, alongside writeback and hybrid capabilities.
* **Device & Hybrid Join Integration:** Supports synchronizing devices and configuring **Microsoft Entra hybrid join** (including Service Connection Point / SCP setup for domain-joined machines).
* **Recoverability & Lifecycle Safety:** Works with Entra ID soft-delete/recycle bin recovery if accounts are accidentally removed, and enables centralized cloud governance.

---

## Primary Use Cases

1. **Standard Single-Forest On-Premises to Entra ID Sync:** Synchronizing an on-premises Windows Server AD DS forest (such as users, groups, and password hashes) to Microsoft Entra ID using **Express settings** or **Custom settings**.
2. **Multiple Disconnected Active Directory Forests:** Connecting separate/disconnected on-premises AD forests to a single Microsoft Entra tenant using the lightweight **Entra Cloud Sync** provisioning agent.
3. **High-Availability Hybrid Provisioning:** Deploying multiple active provisioning agents on member servers to maintain resilient hybrid identity synchronization without managing a heavy database tier on every node.
4. **Hybrid Device Join & Cloud App Access:** Synchronizing domain-joined Windows machines to **Microsoft Entra hybrid join** to support single sign-on and device-aware cloud access.
5. **Selective OU, Domain, or Attribute Filtering:** Using custom configuration options and synchronization rule tools when you need to scope synchronization to specific Organizational Units (OUs), domains, or attributes.

---

## Integration Options

| Integration Method | Purpose & Mechanism |
| :--- | :--- |
| **On-Premises AD DS & Member/Domain Servers** | Hosts the **Entra Connect Sync** installation or **Entra Cloud Sync** provisioning agent (typically on a member server or domain controller) and connects to on-premises AD domains/forests. |
| **Microsoft Entra ID & Entra Admin Center** | Receives synchronized identities and devices, provides cloud provisioning agent management and status monitoring, and enforces Entra ID security and access policies. |
| **SQL Server & Synchronization Rules Editor** | Stores sync engine state/database for Entra Connect Sync (local SQL Express or external SQL Server) and allows inspecting or customizing synchronization rules. |
| **Service Connection Point (SCP) & PowerShell** | Configures **Microsoft Entra hybrid join** for domain-joined devices and supports administrative automation and sync cycle management. |
| **MFA, Recycle Bin & Hybrid Sign-In Features** | Protects admin sign-ins during setup with MFA, supports restoring deleted accounts via the Entra recycle bin, and pairs with **Seamless SSO** or **Entra Domain Services** where needed. |
