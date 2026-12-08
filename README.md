# Microsoft Entra ID Basics & Cloud Identity Lab

I built a standalone Microsoft Entra ID tenant to learn cloud Identity and Access Management (IAM) before connecting my on-premises Active Directory environment to the cloud. My goal was to understand how IAM teams manage cloud identities, assign access and enforce authentication policies.

---

## Key Accomplishments

- Provisioned cloud users, invited a B2B guest and assigned a built-in RBAC role.
- Configured direct and group-based Entra ID P2 licensing and verified inherited licenses.
- Configured Password Protection and Smart Lockout and tested both controls.
- Configured and tested Self-Service Password Reset (SSPR) and number-matching MFA.
- Built a group-scoped Conditional Access policy and verified MFA enforcement in Entra sign-in logs.

---

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Entra ID / Entra ID P2 | Cloud identity and access management |
| Microsoft 365 Admin Center | Direct and group-based licensing |
| Security Groups / Microsoft 365 Groups | Group management and access assignments |
| Microsoft Entra B2B / RBAC | Guest collaboration and delegated access |
| Password Protection / Smart Lockout | Password security and brute-force protection |
| SSPR / Microsoft Authenticator | Password recovery and MFA |
| Conditional Access / Sign-in logs | Authentication policy enforcement and verification |

---

## Table of Contents

1. [Lab 1: Tenant Setup, User Provisioning & Access Administration](#lab-1-tenant-setup-user-provisioning--access-administration)
2. [Lab 2: Basic Group Management & Group-Based Licensing](#lab-2-basic-group-management--group-based-licensing)
3. [Lab 3: Password Protection & Smart Lockout](#lab-3-password-protection--smart-lockout)
4. [Lab 4: Self-Service Password Reset (SSPR)](#lab-4-self-service-password-reset-sspr)
5. [Lab 5: Multifactor Authentication (MFA)](#lab-5-multifactor-authentication-mfa)
6. [Lab 6: Conditional Access Policies](#lab-6-conditional-access-policies)

---

**Weekend 1: November 20–22, 2026 — Core Cloud Identity, Licensing & Access Control**

## **Lab 1: Tenant Setup, User Provisioning & Access Administration**

### **1. Tenant Isolation & Administrative Separation**

* What I Did: Set up an isolated Microsoft Entra ID workforce directory and created a dedicated cloud administrator account (JadonAdmin) with the Global Administrator role.
* Why It Matters in IAM: Separating a daily login from a dedicated administrative account reduces the risk of accidental configuration changes and follows the Principle of Least Privilege.

### **2. Cloud User Provisioning & Authentication Verification**

* What I Did: Created a standard cloud user account for Keith Mazinga (KeithM), configured required directory attributes including Usage location (United States), and verified end-user authentication through the Microsoft My Apps / Microsoft 365 portal.
* Why It Matters in IAM: In enterprise onboarding, creating an account is only the first step—verifying first-time password resets and portal access ensures a new hire can actually authenticate before they start work.

![Keith Mazinga User Creation](01-keith-mazinga-user-creation.png)

![Keith Mazinga End-User Portal Verification](02-keith-mazinga-sso-verification.png)

### **3. License Provisioning & Usage Location Enforcement**

* What I Did: Activated a Microsoft Entra ID P2 evaluation license pool and assigned a license directly to Keith Mazinga through the Microsoft 365 Admin Center, verifying the entitlement synced back to Entra ID (1/100 assigned).
* Why It Matters in IAM: Identity creation and license assignment are separate layers. Setting a user's Usage location is a mandatory prerequisite in Entra ID because cloud service availability and compliance rules are tied to geographic region. Missing this attribute is a common cause of automated onboarding failures.

![Entra ID P2 License Assignment](03-entra-p2-license-assignment.png)

### **4. B2B Guest Collaboration & Delegated RBAC**

* What I Did: Invited an external contractor account using Microsoft Entra B2B collaboration (creating a #EXT# guest identity) and assigned the Attribute Definition Reader built-in role to Keith Mazinga.
* Why It Matters in IAM: External vendors need controlled access to internal resources without receiving full employee privileges, while built-in RBAC roles let helpdesk or junior analysts read specific directory metadata without granting unnecessary write access.

### **5. Directory Population & Bulk Provisioning Concepts**

* What I Did: Provisioned additional employee test accounts (Maya Lin and Devon Brooks) to prepare the directory for group-based access control and reviewed Entra ID's CSV bulk-import schema (UserCreateTemplate.csv) for mass onboarding workflows.
* Why It Matters in IAM: Manual user creation works for one-off requests, but understanding bulk CSV ingestion and attribute mapping is essential when onboarding large groups of hires or preparing for automated HR-driven provisioning.

![Maya Lin User Profile](04-maya-lin-user-provisioning.png)

![Devon Brooks User Profile](05-devon-brooks-user-provisioning.png)

---

## **Lab 2: Basic Group Management & Group-Based Licensing**

### What I Did

In this lab, I set up two different types of groups in Microsoft Entra ID—a Security Group and a Microsoft 365 Group—and configured group-based licensing so test users automatically inherit their Microsoft Entra ID P2 licenses instead of me assigning them one by one.

### Why This Matters in IAM

* Security Groups vs. Microsoft 365 Groups: Security groups are used to control access permissions and license assignments, while Microsoft 365 groups are built for team collaboration and come with a shared group email address.
* Group-Based Licensing: Assigning licenses one user at a time does not scale in a real company. By tying a license to a security group, users automatically inherit the entitlement when they are added to the group and lose it when they are removed.
* Group Ownership: Assigning owners to a group establishes accountability for who manages membership and approves future access reviews.

### Walkthrough & Verification

### **1. Created a Security Group (Lab2-Security-Group)**

I created a cloud Security Group with assigned membership and added two test users (Maya Lin and Devon Brooks) so I could manage their licenses together.

![Lab2 Security Group Overview](images01-lab2-security-group-overview.png)

### **2. Assigned the Entra ID P2 License to the Group**

Instead of assigning licenses individually like I did for Keith Mazinga in Lab 1, I went into the Microsoft 365 admin center and assigned the Microsoft Entra ID P2 license pool directly to Lab2-Security-Group. This increased my active license usage from 1/100 to 3/100.

![Group-Based Licensing Assignment](images02-group-based-licensing-assignment.png)

### **3. Verified Inherited License Assignment**

I checked Maya Lin's profile in the Entra admin center to make sure the license applied properly. Under Assignment Paths, it confirmed her Microsoft Entra ID P2 license (4/4 services enabled) was Inherited from Lab2-Security-Group.

![Inherited License Verification](images03-inherited-license-verification.png)

### **4. Created a Microsoft 365 Group (CFG-All-Hands-M365)**

Next, I created an assigned Microsoft 365 group with its own group email (CFG-All-Hands-M365), set 2 owners, and added 2 direct members.

![CFG All Hands M365 Group Overview](images04-cfg-all-hands-m365-overview.png)

### Key IAM Takeaways From Labs 1 and 2

* Identity vs. Entitlements: Creating a user account and assigning a User Principal Name (UPN) establishes the identity; licenses and RBAC roles control what services and administrative views the user can actually access.
* Attribute Dependencies: Directory attributes like Usage location directly impact downstream license assignments and automation scripts.
* Admin Boundary Awareness: Consumer Microsoft accounts cannot manage Microsoft 365 licensing portals, requiring a dedicated @onmicrosoft.com organizational admin account.

---

## **Lab 3: Password Protection & Smart Lockout**

### What I Did

In this lab, I configured Microsoft Entra Password Protection and Smart Lockout in my tenant to stop users from choosing predictable, organization-related passwords and to block brute-force sign-in attempts against test accounts.

### Why This Matters in IAM

* Custom Banned Passwords: Even when passwords meet standard length and complexity rules, attackers still guess variations tied to the company's name, location, or job roles (such as CFGBank2026!). Enforcing a custom banned password list blocks those predictable patterns automatically.
* Smart Lockout: Standard account lockouts let attackers intentionally lock out real employees by spamming failed logins. Smart Lockout tracks familiar versus unfamiliar locations and ignores repeated guesses of the last three wrong passwords to help protect legitimate users while limiting brute-force attempts.
* Audit Mode Preparation: Enabling Windows Server Active Directory password protection in Audit mode lets an IAM team monitor how password policies affect on-premises accounts without unexpectedly blocking users before full hybrid rollout.

### Walkthrough & Verification

### **1. Configured Smart Lockout & Custom Banned Passwords**

In the Microsoft Entra admin center under Authentication methods > Password protection, I configured:
* Lockout threshold: 5 failed attempts
* Lockout duration in seconds: 60 seconds
* Custom banned password list: Enabled with cfgbank, towson, teller, jadon, and labs
* Windows Server Active Directory password protection: Enabled in Audit mode to prepare for future on-premises Active Directory integration

![Password Protection Settings](images01-password-protection-settings.png)

### **2. Verified Custom Banned Password Enforcement**

I signed in as test user othenialk during a required first-time password update and attempted to use a password containing one of my custom banned keywords. Entra Password Protection rejected the password immediately and prompted for a stronger choice.

![Custom Banned Password Block](images02-banned-password-blocked.png)

### **3. Tested & Verified Smart Lockout (AADSTS50053)**

Next, I tested Smart Lockout on chimaa by entering consecutive unique invalid passwords past the configured lockout threshold. Once the threshold was crossed, Entra triggered a temporary lockout (Your account is temporarily locked to prevent unauthorized use) to block further brute-force attempts.

![Smart Lockout Triggered](images03-smart-lockout-triggered.png)

---

## **Lab 4: Self-Service Password Reset (SSPR)**

### What I Did

In this lab, I configured and tested Microsoft Entra Self-Service Password Reset (SSPR) in my tenant so users in a targeted security group can register recovery methods at sign-in and reset forgotten passwords on their own without calling the IT help desk.

### Why This Matters in IAM

* Scoped Pilot Rollout (Selected Group): Rather than turning SSPR on for an entire company at once, IAM teams scope policies to a specific security group (Lab2-Security-Group) first to validate behavior before broad deployment.
* Multi-Factor Identity Proofing: Requiring 2 authentication methods (such as Email OTP plus Microsoft Authenticator) reduces the risk of account takeover if one recovery channel is compromised.
* Reduced Help Desk Ticket Volume: Password resets are one of the highest-volume IT support requests. Automated SSPR registration at sign-in ensures users set up recovery methods proactively while keeping password changes subject to Entra Password Protection rules.

### Walkthrough & Verification

### **1. Scoped SSPR to a Security Group**

In the Microsoft Entra admin center under Password reset > Properties, I set Self service password reset enabled to Selected and targeted Lab2-Security-Group.

![SSPR Properties Scoped to Security Group](images01-sspr-properties-group-scope.png)

### **2. Configured Two-Method Verification Policy**

Under Password reset > Authentication methods, I set the Number of methods required to reset to 2 and configured the unified Authentication methods policy so users can register and verify with Email OTP and Microsoft Authenticator.

![SSPR Authentication Methods Configuration](images02-sspr-authentication-methods.png)

### **3. Registered Recovery Methods & Initiated SSPR**

After adding test user chimaa to Lab2-Security-Group, I completed the mandatory sign-in registration prompt and initiated a password reset via Forgot my password, verifying both verification step 1 (alternate email code) and verification step 2 (Microsoft Authenticator).

![SSPR Two-Step Verification Challenge](images03-sspr-verification-steps.png)

### **4. Confirmed Successful Password Reset**

After passing both verification challenges and setting a new password compliant with our Lab 3 custom banned password list, Entra confirmed the reset (Your password has been reset).

![SSPR Password Reset Confirmation](images04-sspr-reset-confirmation.png)

---

## **Lab 5: Multifactor Authentication (MFA)**

### What I Did

In this lab, I configured the unified Microsoft Authenticator policy, audited MFA service settings, enabled Per-User MFA in my tenant, and verified both MFA registration and number-matching sign-in enforcement on a test user (KeithM).

### Why This Matters in IAM

* Defending Against MFA Fatigue (Number Matching): Legacy push notifications let users accidentally tap "Approve" when an attacker spams login requests. Enforcing number matching (24) and displaying the application name forces the user to confirm the exact number on their screen before approving.
* Blocking Legacy App Passwords: Disabling app passwords removes one way legacy clients can bypass interactive MFA.
* Balancing Security and Usability: Setting a 14-day trusted device window prevents constant MFA prompts during normal browser sessions while still enforcing periodic re-authentication.

### Walkthrough & Verification

### **1. Configured Microsoft Authenticator Policy**

In the Microsoft Entra admin center under Authentication methods > Policies > Microsoft Authenticator, I enabled OTP codes, verified Require number matching for push notifications was Enabled for All users, and confirmed application name display was active.

![Microsoft Authenticator Settings](images01-authenticator-policy-settings.png)

### **2. Audited MFA Service Settings**

In the Per-user multifactor authentication service settings page, I verified that App passwords were disabled, reviewed Trusted IPs, and confirmed Remember multifactor authentication on trusted device was set to 14 days.

![MFA Service Settings](images02-mfa-service-settings.png)

### **3. Enabled Per-User MFA**

Under the Users tab in Per-User MFA, I enabled MFA on a test account (KeithM) to verify legacy per-user controls before transitioning to Conditional Access policies in Lab 6.

![Per-User MFA Users](images03-per-user-mfa-users.png)

### **4. Completed Microsoft Authenticator Registration**

I signed in as KeithM in a separate private browser session and linked Microsoft Authenticator as the default sign-in method (Authenticator Added).

![Microsoft Authenticator Registered](images04-authenticator-added.png)

### **5. Verified Number-Matching MFA Challenge at Sign-In**

Signing back in as KeithM triggered the Approve sign in request prompt displaying the two-digit number-matching challenge (24) alongside the 14-day trusted device checkbox.

![MFA Number Matching Sign-In Challenge](images05-mfa-number-matching-prompt.png)

---

## **Lab 6: Conditional Access Policies**

### What I Did

In this lab, I disabled tenant-wide Security Defaults and built a group-scoped Conditional Access policy (CA01-Require-MFA-Lab2-Security-Group) in my tenant to enforce Multi-Factor Authentication (MFA) specifically for members of Lab2-Security-Group, verified the MFA prompt and registration flow on a test account (FinnH), and audited the policy evaluation in Microsoft Entra Sign-in logs.

### Why This Matters in IAM

* Conditional Access vs. Security Defaults: Security Defaults provide baseline protection across the tenant. Conditional Access lets IAM teams apply more specific rules based on group membership, application sensitivity, or sign-in risk.
* Break-Glass Admin Exclusion: Excluding a dedicated emergency administrator account from Conditional Access policies helps prevent total tenant lockout if an MFA provider goes down or a policy is misconfigured.
* Controlled Group Rollout & Log Auditing: Scoping MFA policies to a pilot security group (Lab2-Security-Group) lets engineers test user registration and sign-in friction before rolling out enforcement company-wide, while Sign-in logs provide concrete audit proof that policies evaluated properly.

### Walkthrough & Verification

### **1. Disabled Security Defaults & Built the Conditional Access Policy**

In the Microsoft Entra admin center, I turned off Security Defaults under Properties and navigated to Protection > Conditional Access > Policies to create CA01-Require-MFA-Lab2-Security-Group:
* Assignments: Included 1 group (Lab2-Security-Group) and excluded 1 user (my dedicated Global Administrator account, JadonAdmin).
* Target resources: Applied to All resources.
* Access controls (Grant): Set to Require multifactor authentication.
* Enable policy: Switched to On to enforce live sign-in evaluation.

![Conditional Access Policy Details](images01-ca-policy-details.png)

### **2. Verified MFA Enforcement & Registration on Test User (FinnH)**

Next, I signed in as test user FinnH (a member of Lab2-Security-Group) in a separate browser session. The sign-in prompted me to complete registration for Microsoft Authenticator and backup email.

![FinnH MFA Setup Complete](images02-finnh-mfa-setup-complete.png)

### **3. Audited Policy Evaluation in Entra Sign-In Logs**

Finally, I opened Conditional Access > Sign-in logs and inspected the interactive sign-in event for Finn Hines accessing My Apps. Under the Conditional Access tab, the logs confirmed that CA01-Require-MFA-Lab2-Security-Group evaluated with a Result of Success and enforced the Require multifactor authentication grant control.

![Conditional Access Sign-In Logs](images03-ca-signin-logs.png)
