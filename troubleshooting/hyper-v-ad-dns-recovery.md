# Hyper-V Active Directory and DNS Recovery Lab

Recovered a Windows Server 2025 domain controller through two separate incidents: an incomplete computer rename that broke authentication, and a later DNS outage associated with an external virtual switch bound to a disconnected physical adapter.

This home lab demonstrates troubleshooting across Hyper-V networking, Active Directory identity, Windows services, DNS, event logs, and recovery access. Commands document this environment and the actions performed; they are not a universal recovery script.

## Environment

| Component | Configuration |
|---|---|
| Hypervisor | Hyper-V on a Windows laptop |
| Guest | Windows Server 2025 Datacenter Evaluation |
| VM display name | IL-DC1-Server_2025 |
| Domain controller | IL-DC1; the only DC in this lab |
| Domain / forest | vteksolutions.com |
| Roles | Active Directory Domain Services and DNS |
| Original computer name | WIN-4DE43I8JH12 |
| External virtual switch | External_Public_Switch |
| Current physical uplink | Realtek USB GbE Family Controller #2 |
| DC address | Static 10.0.0.19/24 |
| Gateway | Xfinity router, 10.0.0.1 |
| DC DNS client | 127.0.0.1, the local DNS service |
| Reported DHCP configuration after adjustment | 10.0.0.20–10.0.0.253 |

## Incident 1: Domain sign-in failure after a computer rename

### Problem and evidence

After changing the Windows computer name through Settings → System → About → Rename this PC, domain Administrator sign-in failed:

> The security database on the server does not have a computer account for this workstation trust relationship.

The network globe icon initially suggested a connectivity problem, but internet connectivity alone could not explain the AD account error.

Windows reported IL-DC1, while AD retained the original account identity:

| Attribute | Before repair |
|---|---|
| Windows hostname | IL-DC1 |
| Computer object name | WIN-4DE43I8JH12 |
| sAMAccountName | WIN-4DE43I8JH12$ |
| dNSHostName | WIN-4DE43I8JH12.vteksolutions.com |

DNS also resolved the original hostname to 10.0.0.76, although the VM was currently using 10.0.0.19. Netlogon was stopped.

### Troubleshooting and recovery

1. Verified the VM adapter was assigned to the external switch. This established attachment, not complete connectivity.
2. Booted the Windows Server ISO into its recovery command prompt. Inspected `bcdedit /enum` and identified the installed Windows loader before setting `safeboot dsrepair` on that entry.
3. Signed into Directory Services Restore Mode using the recovery Administrator credentials. DSRM access is distinct from normal domain authentication.
4. Used `hostname`, registry hostname queries, and System event 6011 to confirm the rename from WIN-4DE43I8JH12 to IL-DC1 on November 8, 2026.
5. Investigated NETLOGON 5602 and 5774, Directory Service 1224, and NetSetup.log. The setup log validated the requested name but did not demonstrate a completed AD rename. An attempted NTDS registry-value lookup was inconclusive and was not treated as proof of corruption.
6. Shut down and exported the VM before repair because no pre-incident backup was available. This preserved the broken state, not a known-good AD backup.
7. Temporarily enabled DSRM account access during normal startup using `DsrmAdminLogonBehavior=2`, and removed forced DSRM boot. This permitted access while AD DS was running. The temporary access was removed after recovery.
8. Queried the existing computer account through AD Web Services on `localhost`, using domain Administrator credentials. This avoided reliance on broken domain discovery.
9. Inspected names with `netdom computername`. An attempt to add the original hostname as an alternate failed because the domain could not be contacted. The subsequent make-primary step was not run.
10. Corrected the original hostname's stale DNS A record to 10.0.0.19. This alone did not restore Netlogon.
11. Used `net start netlogon` and `sc.exe query netlogon` to obtain exit code 0xC0000064, STATUS_NO_SUCH_USER. This was more informative than the accompanying semaphore message and supported the account-identity mismatch diagnosis.
12. Exported the queried account properties to `DC-account-before-repair.xml`, then corrected the existing account's sAMAccountName and dNSHostName through localhost. The existing object was preserved.
13. Started Netlogon and verified domain discovery with `nltest /dsgetdc:vteksolutions.com /force`.
14. Verified a fresh domain Administrator sign-in and the domain identity with `whoami /user`. Unlocking a recovery session had initially been confused with starting a fresh domain session; a graceful restart provided a fresh sign-in screen.
15. Deleted the temporary DsrmAdminLogonBehavior value.
16. DCDiag exposed remaining old object names. Inspected the computer account, its SPNs, and the server object's dNSHostName and serverReference. Renamed the existing computer and Sites and Services server objects to IL-DC1 using Rename-ADObject.
17. Addressed DHCP instability: moved the router's DHCP starting address above .19 and configured static 10.0.0.19/24 inside the VM. Hyper-V's dynamic MAC option was a separate setting and was left unchanged.

The targeted account correction used the existing object's GUID, rather than creating a replacement account:

```powershell
# Historical operation: $dc and $domainCred were validated earlier in this incident.
$dc | Export-Clixml "$env:USERPROFILE\Desktop\DC-account-before-repair.xml"
Set-ADComputer -Identity $dc.ObjectGUID -SamAccountName 'IL-DC1$' -DNSHostName 'IL-DC1.vteksolutions.com' -Server localhost -Credential $domainCred -ErrorAction Stop
```

### Result

Normal domain sign-in was restored. Netlogon ran, domain discovery returned IL-DC1 at 10.0.0.19, and the Connectivity, Advertising, MachineAccount, NetLogons, and DNS tests passed. Later verbose testing confirmed the IP was static and DNS registration checks passed.

## Incident 2: DNS zones unavailable after the host changed network adapters

### Symptoms

DNS Manager displayed a red indicator on IL-DC1 and a generic Configure a DNS Server screen instead of the expected zones. The screen alone did not establish that the zones had been deleted.

Inside DC1:

- DNS, NTDS, Netlogon, and ADWS showed Running.
- `Get-DnsServerZone -ComputerName localhost` returned WIN32 5, Access denied.
- DNS event 4000 said DNS could not open Active Directory.
- DNS event 4007 said the domain and _msdcs zones could not be opened from their AD application partitions.
- DNS event 4015 reported an AD interface error.
- A local Get-ADComputer query failed with Server instance not found on the given port.
- ADWS event 1202 said the service could not service the NTDS directory instance.
- TCP 9389 was listening, but TCP 389 was absent.
- The guest's Ethernet adapter reported Disconnected.

### Diagnostic commands and what they established

Commands were run in elevated PowerShell. The administrator-token check returned True, ruling out an unelevated console as the simple explanation for Access denied.

```powershell
# Inside DC1
whoami
Get-Service DNS,NTDS,Netlogon,ADWS | Format-Table Name,Status
Get-NetAdapter | Format-Table Name,Status,MacAddress
Get-NetIPConfiguration -InterfaceAlias Ethernet
Get-NetTCPConnection -State Listen |
    Where-Object { $_.LocalPort -in 389,9389 } |
    Format-Table LocalAddress,LocalPort
Get-DnsServerZone -ComputerName localhost
```

Event logs and raw XML were inspected because the displayed DNS messages omitted the underlying codes:

| Event | Binary data | Interpretation used in troubleshooting |
|---|---|---|
| DNS 4000 | 2A230000 | 9002 / 0x232A, DNS server failure |
| DNS 4007 | 0D000000 | 13, invalid data |
| DNS 4015 | 51000000 | Consistent with LDAP 0x51, cannot contact LDAP server |
| ADWS 1202 | Message text | ADWS could not service the directory instance on LDAP 389 |

These errors prompted connectivity and listener checks; they did not prove database corruption or justify recreating zones.

Hyper-V checks had to run on the physical laptop. Running them inside DC1 first produced CommandNotFound errors because the guest was not the Hyper-V management host.

```powershell
# On the physical Hyper-V laptop
hostname
Get-NetAdapter | Format-Table Name,InterfaceDescription,Status
Get-VMSwitch | Format-Table Name,SwitchType,NetAdapterInterfaceDescription
Get-VMNetworkAdapter -VMName 'IL-DC1-Server_2025' |
    Format-Table VMName,Name,SwitchName,Status,MacAddress
```

### Cause established by the host output

| Component | Observed state |
|---|---|
| Realtek USB Ethernet 2 | Up |
| Intel Wi-Fi adapter | Disconnected |
| External_Public_Switch physical binding | Intel Wi-Fi adapter |
| Host external vEthernet | Disconnected |
| DC1 virtual adapter assignment | Correct switch; Hyper-V reported Ok |
| Guest Ethernet link | Disconnected |

The laptop's active uplink was USB Ethernet, but the external switch remained bound to disconnected Wi-Fi. A correct VM-to-switch assignment did not guarantee a working physical uplink. The switch did not automatically follow the laptop's change of network connection.

The binding mismatch was the confirmed network fault. After it was corrected, LDAP returned. DNS still required a service restart before its zones became available. This recovery sequence supports the diagnosis; no separate zone-permission defect was demonstrated.

### Successful fix

On the physical laptop:

1. Opened Hyper-V Manager → Virtual Switch Manager → External_Public_Switch.
2. Changed External network to Realtek USB GbE Family Controller #2, the active adapter.
3. Kept management operating system sharing enabled and applied the change. Rebinding can briefly interrupt the host's network connection.

Inside DC1, verified that Ethernet was Up and the configured IP, gateway, and DNS were intact. LDAP 389 and ADWS 9389 were now listening.

DNS enumeration still failed initially. Restarted only DNS to let it reconnect to AD and reload the existing zones:

```powershell
# Elevated PowerShell inside DC1; briefly interrupts DNS resolution
Restart-Service DNS -ErrorAction Stop
Start-Sleep -Seconds 10
Get-DnsServerZone -ComputerName localhost |
    Format-Table ZoneName,ZoneType,IsDsIntegrated
```

No zones were recreated, and no AD permissions or machine-account passwords were changed during this second recovery.

### Verification

Zone enumeration succeeded:

```text
ZoneName                  ZoneType  IsDsIntegrated
_msdcs.vteksolutions.com   Primary   True
0.in-addr.arpa            Primary   False
127.in-addr.arpa          Primary   False
255.in-addr.arpa          Primary   False
TrustAnchors             Primary   True
vteksolutions.com        Primary   True
```

Then ran:

```powershell
dcdiag /test:Advertising /test:MachineAccount /test:NetLogons /test:DNS
```

| Test | Result after the second recovery |
|---|---|
| Connectivity | PASS |
| Advertising | PASS |
| MachineAccount | PASS |
| NetLogons | PASS |
| DNS — DC and enterprise result | PASS |

An individual PTR query to 192.36.148.17, i.root-servers.net, still appeared as a failure while the overall DNS test passed. Earlier verbose testing identified timeout 1460 for that query; the latest abbreviated output did not independently confirm its error code. This was kept separate from the successfully resolved local zone-loading problem.

## Artifacts created and configuration changes

| Item | Status / purpose |
|---|---|
| Pre-repair Hyper-V export | Created during incident 1; preserves the broken VM state |
| DC-account-before-repair.xml | Queried computer-account property snapshot; not a full AD backup |
| DSRM boot configuration | Temporarily enabled, then removed |
| DsrmAdminLogonBehavior | Temporarily enabled normal-boot recovery access, then deleted |
| AD account attributes and object names | Corrected in place during incident 1 |
| DNS A record | Corrected from the old IP to 10.0.0.19 |
| Static IPv4 / DHCP pool | Stabilized the DC address |
| External switch uplink | Changed from inactive Wi-Fi to active USB Ethernet during incident 2 |
| Existing AD-integrated zones | Reloaded successfully; no replacement zones created |
| ../notes/DC1-quick-notes.txt | Short recurrence checklist accompanying this incident report |

## Lessons learned

- Check the guest link, virtual switch, and physical uplink before assuming DNS data is damaged.
- Service state and functional health are different. ADWS listened on 9389 while the underlying LDAP instance was unavailable.
- Access denied is a symptom requiring context; it did not require changing zone permissions in this case.
- Windows hostname, computer-account name, DNS hostname, object CNs, and SPNs are related but distinct identities.
- Dynamic MAC and DHCP IP assignment are independent configurations.
- A static IP does not compensate for a disconnected virtual network link.
- Recheck the external switch binding when moving a laptop between Wi-Fi, docks, and USB Ethernet.
- Preserve recovery access and evidence during repairs, remove temporary access afterward, and validate with both functional checks and diagnostics.

## Follow-up work and limits

- Confirm a current working backup and recurring system-state backup. Completion was recommended, not demonstrated in this record.
- Review residual old-hostname DNS references identified after incident 1 before removing old records. Later zone enumeration alone does not prove those references were cleaned up.
- Review the separate AD security warnings 3051 and 3054; no changes to those settings were made during these recoveries.
- Test domain client authentication and Group Policy separately; these targeted DC checks do not constitute a complete environment audit.
- The USB Ethernet connection must remain available while the external switch uses it. Rebind intentionally if the host changes uplinks.

## Portfolio summary

Recovered a sole Windows Server 2025 AD DS/DNS domain controller from an incomplete rename and a separate Hyper-V network outage. Used DSRM, event logs, service exit codes, AD queries, listener checks, and physical/virtual adapter inspection to identify causes. Restored authentication and DNS without rebuilding the domain, then verified recovery with passing targeted DCDiag tests.

## References

- [Microsoft: netdom computername](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netdom-computername)
- [Microsoft: Set-ADComputer](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adcomputer)
- [Microsoft: Rename-ADObject](https://learn.microsoft.com/en-us/powershell/module/activedirectory/rename-adobject)
- [Microsoft: DCDiag](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag)
- [Microsoft: DNS events 4000 and 4007](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/dns-zones-do-not-load-event-4000-4007)
- [Microsoft: Hyper-V external switches](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-switch-for-hyper-v-virtual-machines)

This record contains lab hostnames and private IP addresses. Credentials, full domain SIDs, and full object GUIDs are omitted. Review screenshots before publishing.
