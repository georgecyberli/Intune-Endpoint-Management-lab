# Microsoft Intune — Endpoint Management & Device Security Lab

**Topics:** Microsoft Intune, Hybrid Azure AD Join, Conditional Access, Compliance Policies, Win32 App Deployment, Endpoint Security, Zero Trust

![Cloud](https://img.shields.io/badge/Cloud-Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Endpoint%20%26%20Device%20Management-red?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Zero%20Trust-green?style=flat-square)
![Practice](https://img.shields.io/badge/Practice-Hybrid%20Identity-blue?style=flat-square)
![Output](https://img.shields.io/badge/Output-Runbooks-grey?style=flat-square)

A hands-on lab series demonstrating enterprise endpoint management using Microsoft Intune, built as part of a self-directed sysadmin training program. Each lab simulates real-world scenarios found in healthcare and enterprise IT environments, including hybrid identity infrastructure connecting on-premises Active Directory to the cloud.

**Environment:** Microsoft 365 E5 Trial | Azure Student Subscription | Hybrid AD/Entra ID lab, fully isolated from production

---

## Overview

| # | Lab | Skills Demonstrated |
|---|---|---|
| 1 | [Tenant Setup & Hybrid Device Enrollment](#lab-1--tenant-setup--hybrid-device-enrollment) | MDM authority, Entra Connect, Hybrid Azure AD Join |
| 2 | [Compliance Policies](#lab-2--compliance-policies) | Device health checks, BitLocker, password enforcement |
| 3 | [Conditional Access for Device Compliance](#lab-3--conditional-access-for-device-compliance) | Zero Trust enforcement, Report-only testing |
| 4 | [Configuration Profiles](#lab-4--configuration-profiles) | GPO-to-cloud migration, device vs user scoping |
| 5 | [Win32 & Store App Deployment](#lab-5--win32--store-app-deployment) | App packaging, detection rules, silent install |
| 6 | [Endpoint Security](#lab-6--endpoint-security) | Antivirus, disk encryption, firewall enforcement |
| 7 | [Monitoring & Reporting](#lab-7--monitoring--reporting) | Compliance reporting, audit trails, conflict detection |

---

## Lab 1 — Tenant Setup & Hybrid Device Enrollment

**Objective:** Establish Intune as the MDM authority for the tenant and enroll an on-premises, domain-joined device into Intune via Hybrid Azure AD Join — the standard pattern enterprises use while migrating from on-premises AD to cloud management.

### What I Built

- Verified MDM Authority and reviewed Connector Status and Service Health in the Intune tenant
- Installed and configured Microsoft Entra Connect Sync, handling a non-routable domain (`.local`) by mapping UPN to the `mail` attribute
- Diagnosed and resolved an Entra Connect installation failure caused by an offline RID Master domain controller
- Manually created a missing Service Connection Point (SCP) via PowerShell when Entra Connect failed to register it automatically
- Built a Hybrid Azure AD Join GPO and resolved a Group Policy replication failure between two domain controllers
- Set MDM User Scope to enable automatic enrollment, then enrolled a Hybrid-joined device into Intune
- Later migrated Entra Connect from the original domain controller to a second DC ahead of decommissioning the first — including stopping a dual-sync condition where both servers were syncing the same forest simultaneously

### Key Concepts

- A device being Hybrid Azure AD Joined and a device being MDM-enrolled are two separate steps — Hybrid Join alone does not trigger Intune enrollment
- The Service Connection Point (SCP) is what tells domain-joined devices which Entra ID tenant to register with; it must exist in the AD Configuration partition
- Entra Connect requires the RID Master FSMO role to be online to create its service account during installation
- Migrating Entra Connect to a new server requires a fresh install with "use existing sync settings," not an in-place move — and the old server's sync engine must be disabled first to avoid two engines syncing the same forest simultaneously

### Skills Demonstrated

`Hybrid Azure AD Join` `Microsoft Entra Connect` `Service Connection Point` `MDM Auto-Enrollment` `FSMO Troubleshooting` `Identity Migration`

---

## Lab 2 — Compliance Policies

**Objective:** Define and enforce the minimum security baseline a device must meet to be considered trusted, forming the foundation for Zero Trust access decisions.

### What I Built

- Created a Windows compliance policy enforcing BitLocker, Secure Boot, password complexity, and Microsoft Defender requirements
- Configured actions for noncompliance, including automatic device marking and noncompliance scheduling
- Validated real noncompliance results on a VM-based test device (BitLocker fails by design on a VM without TPM — a realistic and explainable hardware limitation)
- Reviewed per-setting compliance breakdowns to identify exactly which requirement failed and why

### Key Concepts

- Compliance Policies check whether a device meets requirements; they do not push or enforce settings themselves — that is the role of Configuration Profiles
- BitLocker compliance failure on virtualized hardware is expected and a known limitation, not a misconfiguration
- Compliance state is the trigger condition that Conditional Access later acts on

### Skills Demonstrated

`Device Compliance Policy` `BitLocker Enforcement` `Password Policy` `Defender Requirements` `Noncompliance Remediation`

---

## Lab 3 — Conditional Access for Device Compliance

**Objective:** Enforce Zero Trust at the access layer — block noncompliant devices from reaching Microsoft 365 resources, regardless of valid user credentials.

### What I Built

- Created a Conditional Access policy requiring device compliance to access Office 365 apps
- Tested the policy in **Report-only** mode first, confirming via sign-in logs exactly what would happen before enforcing anything
- Enabled the policy and confirmed real enforcement — a noncompliant device was blocked from signing into Microsoft 365 with the standard end-user remediation screen
- Reviewed the Company Portal compliance details page showing the exact failed settings (password complexity, device encryption) and Intune's automatic remediation attempt

### Key Concepts

- Compliance Policy + Conditional Access together form the core Zero Trust enforcement chain: evaluate device → act on result
- Report-only mode is the safe way to validate a Conditional Access policy before it can lock out users — this should always be the first step in production
- The end-user experience is intentionally non-technical, redirecting users toward self-remediation rather than showing raw error codes

### Skills Demonstrated

`Conditional Access` `Zero Trust Enforcement` `Report-Only Testing` `Sign-In Log Analysis` `End-User Remediation Flow`

---

## Lab 4 — Configuration Profiles

**Objective:** Replicate Group Policy functionality through Intune Configuration Profiles, including resolving conflicts that occur when both GPO and Intune target the same setting on a Hybrid-joined device.

### What I Built

- Deployed desktop wallpaper and lock screen imagery via Settings Catalog, correcting an initial misconfiguration where a user-scoped setting silently failed on a device with no active Entra ID user session
- Configured a Windows logon legal notice (title and message) matching prior on-premises Group Policy behavior
- Diagnosed and resolved a real GPO-vs-Intune conflict, confirmed via Intune's Device Configuration report showing a policy stuck at zero successful deployments due to a competing GPO

### Key Concepts

- On Hybrid Azure AD Joined devices, Group Policy takes precedence over Intune when both configure the same setting — the GPO must be disabled before the Intune profile can take effect
- Device-scoped settings (e.g. Desktop Image URL) apply regardless of which user is logged in; user-scoped settings require an active Entra ID Primary Refresh Token (PRT), which synced on-premises accounts may not have
- Settings Catalog is the modern, faster-loading approach to Configuration Profiles, replacing the older Administrative Templates UI for most use cases

### Skills Demonstrated

`Configuration Profiles` `Settings Catalog` `GPO-to-Intune Migration` `Conflict Resolution` `Device vs User Scoping`

---

## Lab 5 — Win32 & Store App Deployment

**Objective:** Deploy software to managed devices without manual installation, covering both simple Microsoft Store apps and a fully packaged third-party Win32 executable.

### What I Built

- Deployed Company Portal as a required Microsoft Store app across all devices
- Packaged Sysinternals BGInfo as a Win32 app using the Microsoft Win32 Content Prep Tool, including writing a custom install script
- Diagnosed and corrected a script sequencing bug (a `mkdir` command ordered after file copy commands, causing silent install failures)
- Configured install/uninstall commands, requirement rules, and file-existence detection rules so Intune could correctly report installation state
- Verified deployment status directly from Intune device logs (AppWorkload.log) on the target machine

### Key Concepts

- Win32 app deployment requires three distinct components: the packaged `.intunewin` file, an install/uninstall command, and a detection rule Intune uses to confirm success
- Detection rules prevent unnecessary reinstallation — Intune checks for the rule's condition (e.g. file existence) before attempting to deploy again
- Install behavior context (System vs User) determines whether software is available to every user on a device or only the user logged in at install time

### Skills Demonstrated

`Win32 App Packaging` `IntuneWinAppUtil` `Detection Rules` `Silent Install Scripting` `Deployment Troubleshooting`

---

## Lab 6 — Endpoint Security

**Objective:** Apply dedicated, security-team-owned policies for antivirus, disk encryption, and firewall — separate from general device configuration, mirroring how larger organizations split IT and security ownership.

### What I Built

- Configured a Microsoft Defender Antivirus policy with cloud-delivered protection, real-time monitoring, and scheduled scanning
- Built a BitLocker disk encryption policy covering OS, fixed, and removable drives, including blocking write access to unencrypted removable media
- Deployed a Windows Firewall policy enforcing default-block inbound rules across domain, private, and public network profiles
- Validated policy application on a target device and confirmed expected platform limitations (BitLocker cannot fully encrypt on a VM without TPM, while Defender and Firewall enforced successfully)

### Key Concepts

- Endpoint Security policies are intentionally separate from Configuration Profiles in Intune's design — this mirrors real organizational separation between IT operations and security teams
- BitLocker recovery keys back up automatically to Entra ID on physical hardware; this is a critical safety net that must be verified before broad enforcement in production
- Blocking write access to unprotected removable drives is a standard control against data exfiltration via USB

### Skills Demonstrated

`Microsoft Defender Antivirus` `BitLocker Policy Design` `Windows Firewall Enforcement` `Endpoint Security Architecture`

---

## Lab 7 — Monitoring & Reporting

**Objective:** Establish the daily and weekly reporting workflow a sysadmin uses to monitor fleet-wide device health without manually checking each device.

### What I Built

- Generated and interpreted Device Compliance summary and per-setting noncompliance reports
- Identified a real GPO-vs-Intune configuration conflict directly from the Device Configuration report, cross-referencing it against the conflict resolved in Lab 4
- Reviewed Endpoint Security reporting for Antivirus status and Firewall enablement across managed devices
- Reviewed Intune Audit Logs to understand the who/what/when trail required for security investigations and compliance audits

### Key Concepts

- The "Devices without a compliance policy" report identifies the most overlooked security gap — enrolled devices that are invisible to compliance monitoring entirely
- Configuration conflict detection in reporting is a practical, scalable way to find GPO-vs-Intune issues across hundreds of devices without manual investigation
- Audit logs are required infrastructure for any security investigation, not an optional feature — "who changed this policy and when" must always be answerable

### Skills Demonstrated

`Compliance Reporting` `Conflict Detection` `Endpoint Security Monitoring` `Audit Log Analysis` `Fleet Health Visibility`

---

## Tech Stack

`Microsoft Intune` `Microsoft Entra ID` `Microsoft Entra Connect` `Active Directory` `Group Policy` `Conditional Access` `Hybrid Azure AD Join` `PowerShell` `Microsoft Graph PowerShell` `Azure`
