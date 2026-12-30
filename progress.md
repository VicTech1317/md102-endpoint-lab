# MD-102 study and lab progress

## Baseline

Course: [John Christopher's MD-102 course](https://www.udemy.com/course/md-100windows10course/).
Current supplied bookmark: [Udemy lecture 37481104](https://www.udemy.com/course/md-100windows10course/learn/lecture/37481104#questions).
Exact lecture title, completed sections, course percentage, exam target and study hours: unconfirmed.

Verified cloud subscriptions: Microsoft 365 E5 and Office 365 E5 (no Teams) trials, with both products assigned to the lab administrator. Trial end and non-renewal were verified in the private study tracker. Enabled service plans for the intended enrollment user remain to be checked; private billing details are omitted here.

Learner reports Windows Server 2025 Datacenter Evaluation and client IL-DEVICE1 running Windows 11 Enterprise Evaluation 26H2. The client was observed Running but its console was blank, so edition/build and enrollment remain unverified.

Stages: Studied → Practiced → Verified → Can explain independently. The following completed work was guided; independent repetition has not yet been recorded.

## Completed starting experience

- [x] Recover normal domain sign-in and Netlogon after an incomplete DC rename.
- [x] Repair the existing account identity, remaining AD object names, and stale DNS address.
- [x] Configure static DC addressing and verify the dynamic-IP warning cleared.
- [x] Trace the later DNS/LDAP outage to a disconnected host Wi-Fi switch binding.
- [x] Rebind the switch to active USB Ethernet and verify guest Ethernet Up and LDAP 389 listening.
- [x] Reload existing DNS zones through a DNS service restart and verify targeted DCDiag tests pass.
- [x] Remove temporary normal-boot DSRM access.

## Objective coverage

Reference: [Microsoft study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/md-102), objectives effective October 27, 2026. Recheck before scheduling.

| Objective category | Weight | Current evidence |
|---|---|---|
| Prepare infrastructure for devices | 20–25% | Supporting AD/DNS experience; Entra join and Intune enrollment not verified |
| Manage and maintain devices | 25–30% | Cloud device-management labs planned |
| Protect devices | 15–20% | Labs planned; entitlements unconfirmed |
| Manage and secure applications | 15–20% | Labs planned |
| Optimize endpoint operations through automation, monitoring and reporting | 10–15% | Diagnostic PowerShell used; cloud reporting/automation lab planned |

## Next outcomes

- [x] Verify trial product names, end dates, and administrator product assignments; disable automatic paid conversion while retaining trial access.
- [ ] Confirm enabled service plans for the intended enrollment user.
- [ ] Confirm the current lesson title and completed sections.
- [ ] Verify a supported disposable client VM is available.
- [ ] Complete and verify Entra join / Intune enrollment.
- [ ] Complete a scoped configuration-profile lab.
- [ ] Complete a compliance-policy lab.
- [ ] Complete an application deployment lab.
- [ ] Complete an update-management lab.
- [ ] Complete a reporting or automation lab.
- [ ] Explain both completed incidents without relying on the walkthrough.
- [ ] Record practice assessment results and weak topics.
- [ ] Confirm working backups and follow-up DNS/security review.

## Session entry template

```text
Date:
Lesson / topic:
Exam objective:
Stage before / after:
What I configured:
Expected vs actual result:
Troubleshooting evidence and decisions:
Verification:
What I can explain independently:
Remaining question / next action:
Evidence file links:
```
