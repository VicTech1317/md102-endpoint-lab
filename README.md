# MD-102 Endpoint Administration Lab Portfolio

Hands-on learning toward MD-102, supported by a Hyper-V home lab and a time-limited Microsoft trial with reported access to Intune, Entra, and Security portals.

My starting experience includes recovering a sole Active Directory domain controller after an incomplete rename and resolving a separate AD-integrated DNS outage caused by a Hyper-V external-switch uplink mismatch. Both incidents were verified through command output and targeted DCDiag checks.

**Status:** Certification preparation in progress. The infrastructure incidents below are completed guided labs. Intune and Entra exercises are planned until implementation and verification evidence is recorded. This is home lab experience, not production employment experience or a claim of certification.

## Learning resources and progress

- Course: [MD-102 Endpoint Administrator Associate course with SIMS! — John Christopher](https://www.udemy.com/course/md-100windows10course/).
- The course retains an older MD-100 URL slug, but its public page identifies it as MD-102. The exact lesson title and completion percentage are not yet recorded.
- Exam scope: [Official Microsoft MD-102 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/md-102). The referenced version lists objectives effective October 27, 2026; recheck before scheduling the exam.
- [Study and lab progress](study/progress.md).
- [Lab documentation template](templates/lab-template.md).
- [Quick troubleshooting notes](notes/DC1-quick-notes.txt).

## Lab environment

| Component | Configuration / status |
|---|---|
| Host | Windows laptop with Hyper-V |
| Domain controller VM | IL-DC1-Server_2025; Windows Server 2025 Datacenter Evaluation |
| AD domain / forest | vteksolutions.com; one DC |
| DC roles | AD DS and DNS |
| External switch | External_Public_Switch |
| Latest verified uplink | Realtek USB Ethernet adapter; previously Wi-Fi |
| DC IPv4 | Static 10.0.0.19/24; gateway 10.0.0.1 |
| DC DNS client | 127.0.0.1, the local DNS service |
| DHCP | Xfinity gateway; pool adjusted above the DC address |
| Cloud subscriptions | Microsoft 365 E5 and Office 365 E5 (no Teams) trials verified; products assigned to the lab administrator |
| Intune / Entra / security entitlements | Product-level access verified; enabled service plans for the intended enrollment user still need checking |
| Windows client VM | IL-DEVICE1; reported Windows 11 Enterprise Evaluation 26H2; edition/build confirmation and enrollment remain pending |

Portal access alone does not establish that every feature is licensed. Server 2025 is infrastructure for this lab; endpoint enrollment exercises will use an appropriate supported client OS.

## Completed projects

### 1. Recover domain authentication after an incomplete rename

**Problem:** Renaming Windows from WIN-4DE43I8JH12 to IL-DC1 left its existing AD computer-account identity inconsistent. Domain sign-in failed and Netlogon could not start. A stale DNS A record also pointed at an old address.

**Work performed:** Preserved the VM through an export, used DSRM recovery access, inspected event logs and account attributes through localhost, decoded Netlogon's 0xC0000064 account-lookup error, corrected the existing account and remaining object names, repaired DNS addressing, and stabilized the DC IP. Temporary recovery access was removed afterward.

**Verified result:** Fresh domain Administrator sign-in succeeded; Netlogon and discovery recovered; Connectivity, Advertising, MachineAccount, NetLogons, and DNS tests passed.

### 2. Restore AD-integrated DNS after a Hyper-V uplink change

**Problem:** DNS Manager could not load zones and zone enumeration returned Access denied. Services appeared Running, but LDAP 389 was not listening and the guest adapter was Disconnected.

**Evidence and cause:** Host inspection showed USB Ethernet Up, Wi-Fi Disconnected, and External_Public_Switch still bound to Wi-Fi. The VM's switch assignment was correct, but its physical uplink was inactive. DNS events 4000/4007/4015 and ADWS 1202 supported investigating directory connectivity rather than recreating zones.

**Fix:** Bound the existing switch to the active USB Ethernet adapter. Guest Ethernet and LDAP recovered. Restarted DNS so it could reload the existing AD-integrated zones.

**Verified result:** Both domain zones loaded and all targeted DCDiag tests passed. No replacement zones, permissions changes, or machine-password reset were needed during this incident.

[Detailed evidence, commands, recovery sequence, and limitations for both incidents](troubleshooting/hyper-v-ad-dns-recovery.md).

## Planned MD-102 labs

These are planned exercises, not completed experience. Each will be linked to its own write-up after evidence is captured.

| Lab | Verification goal | Status |
|---|---|---|
| Tenant and license baseline | Identify subscriptions, trial expiry, test accounts and available services | Product assignments and trial end verified; service-plan checks pending |
| Entra join and Intune enrollment | Confirm client join state and matching device records | Planned |
| Configuration profile | Assign to a test scope and observe the intended setting on the client | Planned |
| Compliance policy | Observe a test device's compliance result and explain the evaluated setting | Planned |
| Application deployment | Confirm app assignment, installation and detection/reporting | Planned |
| Update management | Confirm policy application; record actual install results only if observed | Planned |
| Endpoint protection | Verify an available licensed policy and client status | Planned; entitlement-dependent |
| Reporting or automation | Produce a sanitized report or reviewed script with validated output | Planned |

Autopilot, Conditional Access, Intune Suite, Defender and other advanced exercises depend on available licensing, device requirements and lab scope. They are not assumed available simply because their portals can be opened.

## Evidence and documentation approach

For each lab I record the goal, prerequisites, configuration decisions, observed results, troubleshooting, final validation, and remaining gaps. Progress advances through Studied → Practiced → Verified → Can explain independently. Guided execution and independent repetition are recorded separately.

I publish selected screenshots and useful output, not entire chat logs or paid course materials. Failed attempts are included when they explain a decision. A policy being created or assigned does not prove it applied to a device.

The root README is an index; detailed procedures live in lab and incident files. Credentials, tokens, private keys, recovery codes and sensitive exports are excluded. Screenshots and logs must be reviewed before publication. Lab hostnames and private IPs provide context but can be replaced consistently if desired.

## Trial priorities

1. Verify the actual expiration date and subscription/license assignments.
2. Complete enrollment early, since later device-management labs depend on it.
3. Prioritize a small set of verified configuration, compliance, app, update and reporting exercises.
4. Save sanitized evidence and record license-dependent blockers before access expires.
5. Remove test assignments and review subscriptions/renewal settings before the trial ends. No expiration date or future reminder is assumed in this repository.

## Lessons already demonstrated

- Separate DNS, AD authentication and physical network connectivity when troubleshooting overlapping symptoms.
- Check the full chain: guest adapter → virtual switch → physical uplink.
- Distinguish a service's Running status from a working listener and successful request.
- Use specific event and exit codes to narrow hypotheses.
- Preserve existing AD objects and recovery evidence during repair.
- Verify the result and remove temporary recovery access.

## Current limits and follow-up

- MD-102 objective coverage is not complete; infrastructure troubleshooting is supporting experience.
- Course progress, exam date, weekly study schedule and practice scores are not yet supplied.
- Fresh working backups and recurring system-state backups were recommended but not verified.
- Residual old-hostname DNS references and earlier AD security warnings require separate review.
- An external i-root PTR query warning remained while overall DNS passed. Earlier verbose output showed timeout 1460; later abbreviated output did not independently establish its cause.
- This repository records verified work and clearly labels planned exercises; private billing details remain in the separate study tracker.

## Resume-ready project description

**Windows Endpoint and Infrastructure Home Lab — MD-102 preparation**

- Recovered a Windows Server 2025 AD DS/DNS domain controller after an incomplete rename using DSRM, event logs, PowerShell and account-identity inspection; restored domain authentication and verified targeted DCDiag tests.
- Diagnosed a separate DNS outage by tracing a disconnected VM adapter to an inactive Hyper-V physical uplink; restored LDAP connectivity and existing DNS zones, then validated recovery.

Add cloud-management bullets only after the relevant labs are implemented and verified.
