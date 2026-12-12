# Microsoft Entra ID: Seamless Single Sign-On (Seamless SSO)

[![Watch: Mastering MS Entra ID In Tamil - Seamless Single Sign On](https://img.youtube.com/vi/0Tvl84APdRQ/maxresdefault.jpg)](https://youtu.be/0Tvl84APdRQ)

---

## Introduction

**Microsoft Entra Seamless Single Sign-On (Seamless SSO)** is a hybrid identity sign-in feature that automatically signs users into **Microsoft Entra ID** (formerly Azure Active Directory) and connected cloud applications when they are on their corporate network and using domain-joined devices—without requiring them to type their username or password again.

Rather than re-entering credentials on every cloud sign-in prompt or portal, Seamless SSO leverages on-premises **Active Directory Domain Services** and **Kerberos** authentication. When enabled via **Microsoft Entra Connect** (formerly Azure AD Connect), Entra ID creates a computer/service account (`AZUREADSSOACC`) in on-premises Active Directory; when a user on a domain-joined device accesses a cloud app, a Kerberos ticket is issued and decrypted using that account's key to establish a frictionless sign-in experience.

* **Supported Sign-In Methods & Prerequisites:** Seamless SSO works with **Password Hash Synchronization (PHS)** or **Pass-through Authentication (PTA)** (not with federated domains). Enabling it requires domain administrator credentials for each on-premises domain/forest, a Global Administrator account in Entra ID, outbound HTTPS (port **443**) access to `https://autologon.microsoftazuread-sso.com` through any proxy/firewall, and browser/Group Policy configuration (such as site-to-zone assignments and allowing status bar updates via script in the Intranet zone) on domain-joined client machines.

---

## Key Benefits

* **Frictionless Sign-In Experience:** Users on domain-joined corporate devices sign in to cloud apps and portals automatically without re-entering passwords, reducing login fatigue and password-related helpdesk calls.
* **Works With PHS and PTA:** Compatible with both **Password Hash Synchronization** (where password hashes are synced to Entra ID) and **Pass-through Authentication** (where on-premises authentication agents validate passwords against AD).
* **Centralized & Auditable Computer Account:** Creates the `AZUREADSSOACC` computer/service account in on-premises AD, which administrators can place in a dedicated Organizational Unit (OU) and govern with standard AD security and Group Policy workflows.
* **Supports Multi-Forest / Multi-Domain Environments:** Can be configured across domains and forests when appropriate domain credentials and prerequisites are met.
* **Compatible With Conditional Access & MFA
