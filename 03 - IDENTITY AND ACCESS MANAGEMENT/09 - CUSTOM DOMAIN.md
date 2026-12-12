# Microsoft Entra ID Custom Domains

[![Watch: Mastering MS Entra ID in English - Creating Custom Domain](https://img.youtube.com/vi/ub6slOaCiak/maxresdefault.jpg)](https://youtu.be/ub6slOaCiak)

---

## Introduction

When you create a **Microsoft Entra ID** tenant (formerly Azure Active Directory), Microsoft provisions a default initial domain name in the format `<your-tenant>.onmicrosoft.com`. While useful for testing, proof-of-concept (PoC) setups, or fallback scenarios, production enterprise environments typically add and verify their own **custom domain names** (such as `company.com` or `company.co.in`) to align user sign-in names (UPNs), email addresses, and administrative workflows with the organization's brand.

* **Ownership Verification:** Adding a custom domain requires proving ownership through a DNS registrar (such as GoDaddy or Hostinger) by adding a **TXT** or **MX** record (commonly with a **3600-second** TTL) and verifying it in the Microsoft Entra admin center or Azure portal.
* **Subdomain Inheritance:** Once a root custom domain is verified in a tenant, adding subdomains (such as `dev.company.com` or regional domains) is automatically verified within that same directory.
* **Required Permissions:** Domain management requires at least the **Domain Name Administrator** role (or **Global Administrator**). To delete a custom domain, you must first set another domain as primary and remove dependencies (such as users, groups, or app URI references) tied to that domain.

---

## Key Benefits

* **Brand Alignment & Trust:** Replaces default `*.onmicrosoft.com` identifiers with familiar organizational domain names across user sign-ins, emails, and collaboration tools.
* **Streamlined User Provisioning:** Setting a verified custom domain as the **primary domain** makes it the default choice when creating new users, without altering existing users' sign-in names unless explicitly updated.
* **Automatic Subdomain Verification:** Child subdomains under a verified root domain inherit verification automatically, simplifying multi-environment or regional naming setups.
* **Delegated & Least-Privilege Administration:** Supports assigning the **Domain Name Administrator** role to specific IT staff or service desk teams instead of granting broad Global Administrator access.
* **Unified Governance & Scale:** Allows managing up to **5,000** managed domain names per tenant (or up to **2,500** when all domains are configured for on-premises Active Directory federation) through the Microsoft Entra admin center, PowerShell, or Microsoft Graph API.

---

## Primary Use Cases

1. **Production Enterprise Identities:** Standardizing employee User Principal Names (UPNs) and corporate email addresses on your organization's official domain.
2. **Environment & Regional Segmentation:** Using subdomains (such as `dev.*`, `prod.*`, or regional suffixes) to separate test/development environments or align with regional business units.
3. **Hybrid Identity & Federation:** Matching cloud domain names with on-premises Active Directory domains for synchronized logins, Microsoft 365 single sign-on (SSO), and identity federation workflows.
4. **Partner & Multi-Domain Operations:** Supporting multiple verified domains across subsidiaries, acquired companies, or specialized business lines within a single directory.

---

## Integration Options

| Integration Method | Purpose & Mechanism |
| :--- | :--- |
| **DNS Registrars & Hosting Providers** | Configure **TXT** or **MX** verification records (and manage name servers/DNS zones) at your domain registrar to prove domain ownership and enable verification in Entra ID. |
| **Microsoft Entra Admin Center & Azure Portal** | Add custom domains, trigger DNS verification, set the primary domain, manage subdomains, and assign the **Domain Name Administrator** role from a centralized UI. |
| **Microsoft 365 & Collaboration Suites** | Use verified custom domains across **Microsoft 365**, Exchange Online, Teams, and SharePoint for consistent sign-in names, email routing, and SSO experiences. |
| **Microsoft Entra Connect & Federation** | Synchronize on-premises Windows Server Active Directory identities and configure federation so on-premises users sign in seamlessly with their custom domain credentials. |
| **PowerShell & Microsoft Graph API** | Automate domain management, user/group updates, and governance tasks programmatically across scripts and CI/CD or IT operations workflows. |
