
🔐 𝗔𝘇𝘂𝗿𝗲 𝗥𝗕𝗔𝗖 — 𝗪𝗵𝗼 𝗰𝗮𝗻 𝗱𝗼 𝗪𝗵𝗮𝘁, 𝗪𝗵𝗲𝗿𝗲?

Azure RBAC (Role-Based Access Control) is used to manage who has access to Azure resources, what they can do, and at which scope.

Think of it in 3 simple questions:

👤 𝗪𝗛𝗢 → 𝗪𝗵𝗼 𝗴𝗲𝘁𝘀 𝗮𝗰𝗰𝗲𝘀𝘀?User / Group / Service Principal / Managed Identity
🎯 𝗪𝗛𝗔𝗧 → 𝗪𝗵𝗮𝘁 𝗰𝗮𝗻 𝘁𝗵𝗲𝘆 𝗱𝗼?Reader / Contributor / Owner / Custom Role
📍 𝗪𝗛𝗘𝗥𝗘 → 𝗪𝗵𝗲𝗿𝗲 𝗱𝗼𝗲𝘀 𝘁𝗵𝗲 𝗽𝗲𝗿𝗺𝗶𝘀𝘀𝗶𝗼𝗻 𝗮𝗽𝗽𝗹𝘆?Management Group → Subscription → Resource Group → Resource

For example:Developer → Contributor → Resource Group

This means the developer can manage resources within that Resource Group based on the permissions defined by the Contributor role.

👉 Azure RBAC = Who + What + Where

RBAC helps implement least-privilege access, improve security, and control permissions across Azure 

# Microsoft Entra ID & Azure RBAC (Role-Based Access Control)

[![Watch: Mastering MS Entra ID in Tamil - Azure RBAC](https://img.youtube.com/vi/7AdM2dVsrSE/maxresdefault.jpg)](https://youtu.be/7AdM2dVsrSE)

---

## Introduction

While **authentication** verifies *who* an identity is (such as a user, group, service principal, or managed identity), **authorization** controls *what* that identity can do and *where* it can do it.

In the Microsoft ecosystem, **Microsoft Entra ID** (formerly Azure Active Directory) manages directory-level identities and Entra roles across Microsoft cloud services, while **Azure Role-Based Access Control (Azure RBAC)** provides fine-grained authorization for Azure resources. An Azure RBAC role assignment is built on three core pillars:

* **Who (Security Principal):** The identity receiving permissions—typically a **Group** (recommended over individual users), **User**, **Service Principal**, or **Managed Identity**.
* **What (Role Definition):** The set of allowed **Actions** and excluded **NotActions** (along with data actions) that define what tasks can be performed—such as built-in roles (**Reader**, **Contributor**, **Owner**, or specialized roles) or **Custom Roles**.
* **Where (Scope):** The hierarchy level where permissions apply, from broadest to narrowest: **Management Group** → **Subscription** → **Resource Group** → **Resource**.

Azure RBAC follows an **additive model** for role assignments (permissions combine across scopes), while an explicit **Deny** always takes precedence over an **Allow**.

---

## Key Benefits

* **Enforces Least-Privilege Access:** Grants only the specific permissions required for a role or task, starting with minimal access and elevating only when justified.
* **Balances Autonomy and Central Governance:** Lets central security or platform teams control core governance while delegating scoped permissions (such as managing a single resource group or application) to project or support teams.
* **Scales Through Groups and Hierarchy:** Assigning roles to security groups
