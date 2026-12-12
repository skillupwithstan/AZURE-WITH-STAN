# Microsoft Entra ID: User Conversion Options

[![Watch: Mastering MS Entra ID in TAMIL - Convert Guest Users to Local Users](https://img.youtube.com/vi/XBIPk3coHw8/maxresdefault.jpg)](https://youtu.be/XBIPk3coHw8)

---

## Introduction

In **Microsoft Entra ID** (formerly Azure Active Directory), user accounts span categories such as **Member (Local/Cloud) users**, **Guest users** (external collaborators invited via B2B), and **Synchronized users** (identities synced from on-premises Active Directory).

As organizations grow or individual roles evolve—such as a contractor or vendor being hired as a full-time employee, or an internal member moving to an external role—administrators need clean ways to **convert user types and sign-in identities** without recreating accounts or losing existing context. In the Entra admin center, a B2B guest account can be converted to an internal **Member** user (assigning a verified domain UPN suffix and password—auto-generated or custom—while optionally updating email and retaining existing group memberships and assigned roles), and member accounts can similarly be converted back to external guest status when needed.

* **What Carries Over vs. What Needs Attention:** Converting a guest to a member preserves existing group memberships and role assignments intact, sets a new UPN suffix and password (since passwords are not auto-generated or carried over from external consumer providers), and lets you update the email attribute if desired; internal corporate policies, licensing, device enrollment, and governance workflows then apply to the member account.

---

## User Conversion Options

| Conversion Direction / Option | How It Works & Key Behavior |
| :--- | :--- |
| **Guest to Internal Member (B2B Conversion)** | Converts an external B2B guest user into an internal **Member** user in Entra ID; assign a verified UPN suffix and password, optionally update email, and keep group memberships and role assignments intact. |
| **Member to External Guest** | Converts an internal member account back to an external **Guest** user when an individual transitions out of an internal member role to external collaboration. |
| **User Type & Property Updates (UPN, Email, Password)** | Updates the user's `User type` (`Member` vs. `Guest`), User Principal Name (UPN) suffix, email address, and initial credentials/password during or after conversion. |
| **Directory & Lifecycle Transitions (Sync / Re-Provisioning)** | Aligns accounts with organizational directory structure—such as moving cloud-only accounts into directory-synced or HR/
