# AD Learning Path 36 — Create and Use a gMSA

## Objective
Create a group Managed Service Account, authorize `SRV01` to use it, and run a compatible service or task without storing a static password.

## Prerequisites
- Healthy KDS root key
- Domain-joined `SRV01`
- Service-host security group
- Supported application or scheduled task

## Setup
1. Check for a KDS root key. In a multi-DC environment, allow replication time before use.
2. Create `GG-gMSA-Lab-Hosts` and add `SRV01$`.
3. Create `gMSA-LabSvc` and authorize the host group to retrieve its managed password.
4. Restart `SRV01` or refresh its group token.
5. Install and test the gMSA on `SRV01`.
6. Configure a compatible service/task to use `CORP\gMSA-LabSvc$` without a manually supplied password.
7. Validate service start, SPNs, host authorization, and event logs.

```powershell
Get-KdsRootKey
New-ADGroup -Name 'GG-gMSA-Lab-Hosts' -GroupScope Global -GroupCategory Security `
    -Path 'OU=Groups,DC=corp,DC=lab'
Add-ADGroupMember 'GG-gMSA-Lab-Hosts' 'SRV01$'

New-ADServiceAccount -Name 'gMSA-LabSvc' `
    -DNSHostName 'gMSA-LabSvc.corp.lab' `
    -PrincipalsAllowedToRetrieveManagedPassword 'GG-gMSA-Lab-Hosts'

# On SRV01
Install-ADServiceAccount 'gMSA-LabSvc'
Test-ADServiceAccount 'gMSA-LabSvc'
```

## Validation
```powershell
Get-ADServiceAccount 'gMSA-LabSvc' -Properties PrincipalsAllowedToRetrieveManagedPassword
Test-ADServiceAccount 'gMSA-LabSvc'
setspn.exe -L gMSA-LabSvc
Get-WinEvent -LogName System -MaxEvents 50
```

## Evidence
Store KDS state, host-group membership, gMSA properties, successful account test, service/task evidence, SPNs, troubleshooting, and final result under `evidence/`.

## Troubleshooting
- Test returns False: refresh host group membership, verify the KDS key, and inspect retrieval permissions.
- Service logon fails: include the trailing `$` and follow the application's gMSA requirements.
- SPN conflict: identify and resolve duplicate SPNs before use.

## Security notes
A gMSA removes static human-managed service passwords. Authorize only required hosts and avoid interactive logon unless explicitly required.

## Cleanup
Stop dependent services, remove the account from hosts, delete the AD service account, and remove the disposable host group.

## References
- Microsoft Learn: Group Managed Service Accounts
- Microsoft Learn: KDS root key

## Next activity
`AD-Learning-Path-37-Configure-an-AD-Integrated-DNS-Zone`
