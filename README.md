# Command-Shell-2-PowerShell
## Command Shell to PowerShell Built-in Equivalents

> Only commands with **native PowerShell cmdlets** that ship with Windows — no extra modules, no Sysinternals.

---

## File System

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `CD` / `CHDIR` | `Set-Location` / `Get-Location` | Change / display current directory |
| `COPY` | `Copy-Item` | Copy files |
| `DEL` / `ERASE` | `Remove-Item` | Delete files |
| `DIR` | `Get-ChildItem` | List directory contents |
| `FC` | `Compare-Object` | Compare two files |
| `FIND` | `Select-String` | Search for text in a file |
| `FINDSTR` | `Select-String` | Search for string patterns |
| `MD` / `MKDIR` | `New-Item -ItemType Directory` | Create a directory |
| `MKLINK` | `New-Item -ItemType SymbolicLink` | Create symbolic links |
| `MOVE` | `Move-Item` | Move files |
| `RD` / `RMDIR` | `Remove-Item -Recurse` | Remove a directory |
| `REN` / `RENAME` | `Rename-Item` | Rename files |
| `REPLACE` | `Copy-Item -Force` | Replace files |
| `TREE` | `Get-ChildItem -Recurse` | Display folder structure |
| `TYPE` | `Get-Content` | Display file contents |
| `XCOPY` | `Copy-Item -Recurse` | Copy files and directory trees |
| `ATTRIB` | `Get-ItemProperty` / `Set-ItemProperty` | File attributes |
| `COMP` | `Compare-Object` | Compare files |

---

## Process & Task Management

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `START` | `Start-Process` | Start a program |
| `TASKLIST` | `Get-Process` | List running processes |
| `TASKKILL` | `Stop-Process` | Kill a running process |

---

## Networking

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `CURL` | `Invoke-WebRequest` / `Invoke-RestMethod` | Transfer data from URL |
| `GETMAC` | `Get-NetAdapter` | Display MAC addresses |
| `IPCONFIG` | `Get-NetIPConfiguration` / `Get-NetIPAddress` | IP configuration |
| `NETSTAT` | `Get-NetTCPConnection` / `Get-NetUDPEndpoint` | Network statistics |
| `NSLOOKUP` | `Resolve-DnsName` | DNS lookup |
| `PING` | `Test-Connection` | Test network connectivity |
| `ROUTE` | `Get-NetRoute` / `New-NetRoute` | Manipulate routing table |
| `TRACERT` | `Test-NetConnection -TraceRoute` | Trace route to host |
| `ARP` | `Get-NetNeighbor` | Display ARP cache |

---

## Disk & Storage

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `CHKDSK` | `Repair-Volume` | Check disk integrity |
| `DEFRAG` | `Optimize-Volume` | Defragment disk |
| `DISKPART` | `Get-Disk`, `Get-Partition`, `New-Partition` | Disk partition manager |
| `FORMAT` | `Format-Volume` | Format a disk |
| `LABEL` | `Set-Volume -NewFileSystemLabel` | Change volume label |
| `VOL` | `Get-Volume` | Display disk volume label |

---

## Services

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `SC` | `Get-Service`, `Set-Service`, `New-Service`, `Start-Service`, `Stop-Service` | Service Control |
| `NET START/STOP` | `Start-Service` / `Stop-Service` | Start or stop services |
| `SCHTASKS` | `Get-ScheduledTask`, `Register-ScheduledTask`, etc. | Scheduled Tasks |

---

## Registry

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `REG` | `Get-ItemProperty`, `Set-ItemProperty`, `New-ItemProperty`, `Remove-ItemProperty` | Registry operations |

---

## User & Group Management

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `NET USER` | `Get-LocalUser`, `New-LocalUser`, `Set-LocalUser` | Manage local users |
| `NET LOCALGROUP` | `Get-LocalGroup`, `New-LocalGroup`, `Add-LocalGroupMember` | Manage local groups |

---

## Security & Permissions

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `iCACLS` | `Get-Acl`, `Set-Acl` | File/folder permissions |
| `CACLS` | `Get-Acl`, `Set-Acl` | File ACLs (legacy) |
| `TAKEOWN` | `Set-Acl` | Take file ownership |

---

## Environment & Shell

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `CLS` | `Clear-Host` | Clear the screen |
| `COLOR` | `$Host.UI.RawUI.ForegroundColor` | Set console colors |
| `DATE` | `Get-Date` / `Set-Date` | Display/set date |
| `ECHO` | `Write-Output` / `Write-Host` | Display messages |
| `EXIT` | `Exit` | Exit the shell |
| `HELP` | `Get-Help` | Display command help |
| `MORE` | `Out-Host -Paging` | Paginated output |
| `PAUSE` | `Read-Host` / `Pause` | Pause execution |
| `PATH` | `$env:PATH` | Display/set PATH |
| `PROMPT` | `function prompt { ... }` | Customize prompt |
| `SET` | `$env:VARNAME` / `Get-Variable` | Environment variables |
| `SETX` | `[Environment]::SetEnvironmentVariable()` | Set persistent env vars |
| `TIME` | `Get-Date` / `Set-Date` | Display/set time |
| `TITLE` | `$Host.UI.RawUI.WindowTitle = "Title"` | Set window title |
| `VER` | `$PSVersionTable` / `[Environment]::OSVersion` | Display OS version |
| `HOSTNAME` | `$env:COMPUTERNAME` | Display computer name |
| `WHOAMI` | `[Security.Principal.WindowsIdentity]::GetCurrent()` | Current user info |

---

## Scripting Constructs

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `CALL` | `& script.ps1` / `. script.ps1` | Call script/subroutine |
| `CHOICE` | `Read-Host` / `$host.UI.PromptForChoice()` | Prompt user to choose |
| `FOR` | `ForEach-Object` / `foreach` / `for` | Loop construct |
| `FOR /F` | `Get-Content` + pipeline | Parse command/file output |
| `GOTO` | `if/else`, `switch`, functions | Branch to label |
| `IF` | `If` / `Switch` | Conditional processing |
| `REM` / `::` | `#` | Comments |
| `SHIFT` | `$args` array indexing | Shift parameters |
| `TIMEOUT` | `Start-Sleep` | Delay execution |

---

## Printing

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `PRINT` | `Out-Printer` | Print a file |

---

## Event Logging

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `EVENTCREATE` | `Write-EventLog` | Create event log entry |
| `WEVTUTIL` | `Get-WinEvent` | Query/manage event logs |

---

## System Info

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `SYSTEMINFO` | `Get-ComputerInfo` | Detailed system config |
| `DRIVERQUERY` | `Get-CimInstance Win32_PnPSignedDriver` | List installed drivers |

---

## BitLocker

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `MANAGE-BDE` | `Enable-BitLocker`, `Get-BitLockerVolume`, `Suspend-BitLocker` | BitLocker management |

---

## Miscellaneous

| CMD Command | PowerShell Equivalent | Description |
|---|---|---|
| `BITSADMIN` | `Start-BitsTransfer` / `Get-BitsTransfer` | BITS file transfers |
| `CLIP` | `Set-Clipboard` / `Get-Clipboard` | Clipboard operations |
| `DISM` | `Enable-WindowsOptionalFeature`, `Get-WindowsOptionalFeature` | Image servicing |
| `EXPLORER` | `Invoke-Item` / `Start-Process explorer` | Open Explorer |
| `RUNAS` | `Start-Process -Credential` | Run as another user |
| `SHUTDOWN` | `Stop-Computer` / `Restart-Computer` | Shutdown or restart |
| `SUBST` | `New-PSDrive` | Map path to drive letter |
| `TZUTIL` | `Get-TimeZone` / `Set-TimeZone` | Time zone utility |
| `SIGCHECK` | `Get-AuthenticodeSignature` | Verify file signatures |
| `WHERE` | `Get-Command` | Locate files on PATH |
| `CERTUTIL` | `Get-Certificate`, `Export-Certificate`, `Import-Certificate` | Certificate utility |
| `GPRESULT` | `Get-GPResultantSetOfPolicy` | Group Policy results |
| `GPUPDATE` | `Invoke-GPUpdate` | Refresh Group Policy |
| `EXPAND` | `Expand-Archive` | Expand compressed files |
| `TAR` | `Compress-Archive` / `Expand-Archive` | Archive files |

---

> All commands listed above use cmdlets that **ship with Windows PowerShell 5.1+** out of the box. No additional installation required.

---
---

# RSAT / Active Directory Commands

> These commands require the **Remote Server Administration Tools (RSAT)** feature to be installed.

## AD User, Group & Computer Management

| CMD Command | PowerShell Equivalent (AD Module) | Description |
|---|---|---|
| `DSADD user` | `New-ADUser` | Create an AD user |
| `DSADD group` | `New-ADGroup` | Create an AD group |
| `DSADD computer` | `New-ADComputer` | Create an AD computer |
| `DSGET user` | `Get-ADUser` | Get AD user properties |
| `DSGET group` | `Get-ADGroup` / `Get-ADGroupMember` | Get AD group properties |
| `DSGET computer` | `Get-ADComputer` | Get AD computer properties |
| `DSQUERY user` | `Get-ADUser -Filter` / `Search-ADAccount` | Search for AD users |
| `DSQUERY group` | `Get-ADGroup -Filter` | Search for AD groups |
| `DSQUERY computer` | `Get-ADComputer -Filter` | Search for AD computers |
| `DSMOD user` | `Set-ADUser` | Modify an AD user |
| `DSMOD group` | `Set-ADGroup` / `Add-ADGroupMember` | Modify an AD group |
| `DSMOD computer` | `Set-ADComputer` | Modify an AD computer |
| `DSMOVE` | `Move-ADObject` | Move AD objects between OUs |
| `DSRM` | `Remove-ADObject` | Remove AD objects |

---

## AD Domain & Trust Tools

| CMD Command | PowerShell Equivalent (AD Module) | Description |
|---|---|---|
| `NETDOM` | `Add-Computer`, `Get-ADDomain`, `Get-ADForest` | Domain join / trust management |
| `NLTEST` | `Test-ComputerSecureChannel`, `Get-ADDomain`, `Get-ADTrust` | Domain trust diagnostics |
| `NTDSUTIL` | Various AD cmdlets / `ntdsutil` (external) | AD database maintenance |
| `CSVDE` | `Import-Csv \| New-ADUser` / `Get-ADUser \| Export-Csv` | CSV directory exchange |
| `DSREGCMD` | `dsregcmd` (external) / `Get-CimInstance MDM_DevDetail` | Azure AD join status |

---

## AD Permissions & SPN

| CMD Command | PowerShell Equivalent (AD Module) | Description |
|---|---|---|
| `DSACLS` | `Get-Acl "AD:\..."` / `Set-Acl` | AD object permissions |
| `SETSPN` | `Get-ADUser -Properties servicePrincipalName` / `Set-ADUser` | Manage Service Principal Names |
| `NTRIGHTS` | `Grant-ADFineGrainedPasswordPolicy` / `secedit` | Edit user account rights |

---

## Group Policy

| CMD Command | PowerShell Equivalent (GroupPolicy Module) | Description |
|---|---|---|
| `GPRESULT` | `Get-GPResultantSetOfPolicy` | Group Policy results |
| `GPUPDATE` | `Invoke-GPUpdate` | Force Group Policy refresh |
| `LGPO` | `Get-GPO`, `Set-GPRegistryValue`, `New-GPO` | Local/domain Group Policy |

---

## DNS Server (RSAT DNS Tools)

| CMD Command | PowerShell Equivalent (DnsServer Module) | Description |
|---|---|---|
| `DNSCMD` | `Get-DnsServerZone`, `Add-DnsServerResourceRecord`, etc. | DNS server management |

---
---

# Standalone CMD Commands (No PowerShell Equivalent)

> These commands have **no native PowerShell cmdlet equivalent**. They run as standalone `.exe` programs and can still be called directly by name in a PowerShell session.

## System & Boot

| CMD Command | How to Run in PS | Description |
|---|---|---|
| `BCDBOOT` | `bcdboot` | Boot config data setup |
| `BCDEDIT` | `bcdedit` | Edit Boot Configuration Data |
| `BOOTREC` | `bootrec` (Recovery Environment only) | Fix boot records |
| `REAGENTC` | `reagentc` | Recovery environment config |
| `SFC` | `sfc /scannow` | System File Checker |
| `WPEUTIL` | `wpeutil` (WinPE only) | Windows PE utilities |

---

## Disk & File Utilities

| CMD Command | How to Run in PS | Description |
|---|---|---|
| `CHKNTFS` | `chkntfs` | Schedule boot-time CHKDSK |
| `COMPACT` | `compact` | NTFS file compression |
| `CONVERT` | `convert` | Convert FAT → NTFS |
| `DISKSHADOW` | `diskshadow` | Volume Shadow Copy scripting |
| `ESENTUTL` | `esentutl` | ESE database utility |
| `RECOVER` | `recover` | Recover data from bad disk |
| `ROBOCOPY` | `robocopy` | Robust file copy (no PS cmdlet equiv) |
| `EXTRACT` | `extract` | Extract CAB files (legacy) |
| `MAKECAB` | `makecab` | Create CAB archive files |

---

## Networking (Standalone)

| CMD Command | How to Run in PS | Description |
|---|---|---|
| `FTP` | `ftp` | FTP client |
| `NETSH` | `netsh` | Network shell configuration |
| `NBTSTAT` | `nbtstat` | NetBIOS over TCP/IP stats |
| `PATHPING` | `pathping` | Trace + packet loss stats |
| `PORTQRY` | `portqry` (separate download) | TCP/UDP port scanner |
| `RASDIAL` | `rasdial` | Dial a RAS/VPN connection |
| `RASPHONE` | `rasphone` | RAS phonebook UI |
| `TELNET` | `telnet` (optional feature) | Telnet client |
| `PKTMON` | `pktmon` | Packet monitor |

---

## Security & Crypto

| CMD Command | How to Run in PS | Description |
|---|---|---|
| `CIPHER` | `cipher` | Encrypt/decrypt EFS files |
| `AUDITPOL` | `auditpol` | Audit policy configuration |
| `SUBINACL` | `subinacl` (Resource Kit) | Edit security descriptors |
| `XCACLS` | `xcacls` (Resource Kit, legacy) | Extended CACLS |

---

## Installer & Package

| CMD Command | How to Run in PS | Description |
|---|---|---|
| `MSIEXEC` | `msiexec` | MSI package installer |
| `WUSA` | `wusa` | Windows Update standalone installer |
| `WUAUCLT` | `wuauclt` | Windows Update client (legacy) |
| `WINGET` | `winget` | Windows Package Manager |
| `SLMGR` | `slmgr` (vbs) | Software Licensing Manager |
| `CHANGEPK` | `changepk` | Change Windows product key |

---

## Display, Power & Hardware

| CMD Command | How to Run in PS | Description |
|---|---|---|
| `DISPLAYSWITCH` | `displayswitch` | Switch display mode |
| `POWERCFG` | `powercfg` | Power configuration |
| `DEVCON` | `devcon` (WDK download) | Device manager CLI |
| `MODE` | `mode` | Configure serial/console devices |
| `PNPUTIL` | `pnputil` | Plug and Play driver utility |

---

## Remote Desktop & Terminal Services

| CMD Command | How to Run in PS | Description |
|---|---|---|
| `MSTSC` | `mstsc` | Remote Desktop client |
| `MSG` | `msg` | Send message to user session |
| `LOGOFF` | `logoff` | Log off a session |
| `QUERY SESSION` / `QWINSTA` | `query session` | Query terminal sessions |
| `QUERY USER` / `QUSER` | `query user` | Query logged-on users |
| `QUERY PROCESS` / `QPROCESS` | `query process` | Query session processes |
| `RESET SESSION` | `reset session` | Reset a terminal session |
| `TSDISCON` | `tsdiscon` | Disconnect a terminal session |

---

## Misc Standalone

| CMD Command | How to Run in PS | Description |
|---|---|---|
| `BREAK` | N/A (legacy, no-op) | CTRL+C checking (legacy) |
| `CLEANMGR` | `cleanmgr` | Disk cleanup wizard |
| `COREINFO` | `coreinfo` (Sysinternals) | CPU/cache topology |
| `DELTREE` | N/A (legacy) | Delete directory tree (old DOS) |
| `DOSKEY` | `doskey` | Command-line macro/history |
| `EXPLORER` | `explorer` | Windows Explorer |
| `FLTMC` | `fltmc` | Minifilter driver manager |
| `FONDUE` | `fondue` | Features on Demand enabler |
| `FREEDISK` | N/A (Resource Kit) | Check free disk space |
| `FSUTIL` | `fsutil` | Advanced file system utility |
| `IEXPRESS` | `iexpress` | Self-extracting archive wizard |
| `IFMEMBER` | N/A (Resource Kit) | Check group membership |
| `INUSE` | N/A (Resource Kit) | Replace locked files on reboot |
| `KLIST` | `klist` | Kerberos ticket list |
| `LODCTR` | `lodctr` | Load perf counter strings |
| `LOGMAN` | `logman` | Performance log manager |
| `MBR2GPT` | `mbr2gpt` | Convert MBR to GPT |
| `MOUNTVOL` | `mountvol` | Create/delete mount points |
| `NMBIND` | `nmbind` | Network binding |
| `NTBACKUP` | N/A (deprecated) | Legacy backup (pre-Vista) |
| `NVSPBIND` | `nvspbind` | Hyper-V network bindings |
| `REGEDIT` | `regedit` | Registry editor GUI |
| `REGSVR32` | `regsvr32` | Register/unregister COM DLLs |
| `REGINI` | `regini` | Set registry permissions |
| `RMTSHARE` | N/A (Resource Kit) | Manage remote shares |
| `RUNDLL32` | `rundll32` | Invoke DLL functions |
| `SCRIPTRUNNER` | `scriptrunner` | Run scripts sequentially |
| `SHARE` | `share` (legacy) | Display shared resources |
| `SHORTCUT` | N/A (Resource Kit) | Create shortcuts from CLI |
| `SXSTRACE` | `sxstrace` | Side-by-side assembly tracing |
| `TYPEPERF` | `typeperf` | Performance counter output |
| `VMCONNECT` | `vmconnect` | Hyper-V VM console |
| `W32TM` | `w32tm` | Windows Time service |
| `WECUTIL` | `wecutil` | Event collector configuration |
| `WINDIFF` | N/A (SDK/legacy) | Visual file diff |
| `WINMGMT` | `winmgmt` | WMI infrastructure control |
| `WINRM` | `winrm` | WinRM config (use `*-WSMan*` for scripting) |
| `WINRS` | `winrs` | Remote shell (use `Invoke-Command` instead) |
| `WPR` | `wpr` | Windows Performance Recorder |
| `WT` | `wt` | Windows Terminal launcher |
