# Microsoft Entra ID (formerly Azure Active Directory)

[![Watch: AZURE IN TAMIL - MICROSOFT ENTRA ID - PART 1](https://img.youtube.com/vi/v_w0IwGCCFU/maxresdefault.jpg)](https://youtu.be/v_w0IwGCCFU)

---

## Introduction

**Microsoft Entra ID** (previously known as **Azure Active Directory** or **Azure AD**) is Microsoft’s cloud-based **Identity and Access Management (IAM)** and **Identity-as-a-Service (IDaaS)** solution. 

While traditional **Windows Server Active Directory** manages identities, computers, and permissions inside an on-premises network, Microsoft Entra ID provides centralized authentication and authorization for cloud applications, Microsoft online services, and hybrid enterprise environments using modern open-source identity protocols (such as OAuth 2.0, OpenID Connect, SAML, and WS-Federation).

* **Default Directory & Domain:** Every Microsoft cloud tenant (Azure, Microsoft 365, Dynamics 365) automatically receives a default Entra ID tenant with an `*.onmicrosoft.com` domain, with full support for adding and verifying custom organizational domains.

---

## Key Benefits

* **Centralized Identity & Single Sign-On (SSO):** Users authenticate once with a single set of credentials to access Microsoft 365, Azure resources, and thousands of third-party SaaS applications (e.g., ServiceNow, Salesforce, Workday, Box, Concur, Adobe).
* **Multi-Factor Authentication (MFA) & Passwordless Sign-In:** Enforces strong authentication combining something you know (password), something you have (mobile device/authenticator app), and something you are (biometrics), reducing credential-based attacks.
* **Conditional Access:** Evaluates real-time context—such as user role, device compliance, IP address, geographic location, and sign-in risk—to dynamically allow, block, or require additional verification before granting access.
* **Identity Protection:** Uses automated anomaly detection to flag and block suspicious sign-in patterns (e.g., impossible travel across regions or compromised credentials) and prompts users or admins to remediate risks.
* **Privileged Identity Management (PIM):** Provides just-in-time (JIT), time-bound, and approval-based elevation for administrative roles, enforcing the Principle of Least Privilege.
* **Self-Service & Unified Governance:** Empowers end users with self-service password resets and access/group requests while giving administrators a unified portal (**Microsoft Entra Admin Center**) with detailed sign-in logs, insights, and dynamic group memberships.

---

## Primary Use Cases

1. **Enterprise Workforce IAM:** Managing employee lifecycle, role-based access control (RBAC), and SSO across internal and cloud-hosted business applications.
2. **Hybrid Cloud & Legacy App Modernization:** Extending cloud identities to on-premises infrastructure and legacy applications so organizations can modernize at their own pace without maintaining separate identity silos.
3. **Business-to-Business (B2B) Collaboration:** Inviting external partners, vendors, contractors, and guest users (including Gmail or external corporate accounts) to collaborate securely using their existing identities.
4. **Business-to-Consumer (B2C) Customer Identity:** Providing scalable, branded sign-up, sign-in, and profile management for external customer-facing web and mobile applications.
5. **Mobile Device & Endpoint Security:** Integrating natively with **Microsoft Intune** to enforce device compliance policies before allowing mobile or desktop devices to access corporate data.

---

## Integration Options

| Integration Method | Purpose & Mechanism |
| :--- | :--- |
| **Microsoft Entra Connect** *(formerly Azure AD Connect)* | Continuously synchronizes on-premises Windows Server Active Directory users, groups, and password hashes with Microsoft Entra ID for a seamless hybrid identity. |
| **Microsoft Entra Application Proxy** | Publishes on-premises web applications (such as legacy Kerberos, NTLM, or header-based apps) securely to remote users through Entra ID authentication without opening inbound firewall ports. |
| **Identity Federation** | Integrates with existing on-premises or third-party identity providers (such as AD FS) to support federated SSO workflows across complex multi-directory environments. |
| **Native Microsoft Ecosystem** | Deeply integrated out of the box with **Microsoft Azure**, **Microsoft 365** (Outlook, Teams, SharePoint), **Dynamics 365**, and **Microsoft Intune** for unified access and device management. |
| **Enterprise SaaS & Custom Apps** | Connects to thousands of pre-integrated third-party cloud apps via SAML/OIDC and supports automated HR-driven provisioning, bulk CSV imports, PowerShell, and Azure CLI automation. |
