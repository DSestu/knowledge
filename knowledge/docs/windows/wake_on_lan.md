# Wake-on-LAN from power off

Context: the desktop (Gigabyte B650 GAMING X AX V2, Realtek 2.5GbE) would not wake from shutdown on a magic packet (2026-12). The NIC's `Wake on Magic Packet` was `Disabled`, while `Shutdown Wake-On-Lan` was `Enabled`. On Realtek, both are needed: `Shutdown Wake-On-Lan` keeps the NIC powered in S5, `Wake on Magic Packet` makes it react to the packet.

Things that turn it off:

* `Disable-NetAdapterPowerManagement` (used in [remote recovery](remote_recovery.md)) disables every power feature, WoL included.
* A Windows Update or Gigabyte Control Center driver update: the Realtek INF has sections defaulting `*WakeOnMagicPacket` to `0`.
* A BIOS update or CMOS reset puts ErP and Wake on LAN back to defaults (BIOS needs ErP `Disabled`, Wake on LAN `Enabled`).

## Enable it

Elevated PowerShell:

```powershell
Set-NetAdapterAdvancedProperty -Name "Ethernet" -DisplayName "Wake on Magic Packet" -DisplayValue "Enabled"
```

Check: after shutdown, the port's link LED must stay lit.

## Keep it enabled

A startup task as SYSTEM re-applies the setting if anything reset it. It only writes when a value is wrong, so a normal boot doesn't bounce the link. The adapter is matched by description since a driver reinstall can rename it.

Elevated PowerShell:

```powershell
@'
$n = (Get-NetAdapter -Physical | ? InterfaceDescription -like '*2.5GbE*').Name
foreach ($k in '*WakeOnMagicPacket','S5WakeOnLan') {
  if ((Get-NetAdapterAdvancedProperty -Name $n -RegistryKeyword $k).RegistryValue -ne '1') {
    Set-NetAdapterAdvancedProperty -Name $n -RegistryKeyword $k -RegistryValue 1
  }
}
'@ | Set-Content C:\ProgramData\keep-wol.ps1

Register-ScheduledTask -TaskName "Keep WoL enabled" -User SYSTEM -RunLevel Highest `
  -Trigger (New-ScheduledTaskTrigger -AtStartup) `
  -Action (New-ScheduledTaskAction -Execute powershell.exe -Argument '-NoProfile -ExecutionPolicy Bypass -File C:\ProgramData\keep-wol.ps1')
```

Test it once with `Start-ScheduledTask "Keep WoL enabled"`.

## Remote shutdown, then boot back signed in and locked

`shutdown /sg /f /t 0`: shut down now (`/f` closes apps without asking; Windows only implies it when `/t` > 0), and on the next boot sign the last user in, lock the session, and restart registered apps (Automatic Restart Sign-On, ARSO). Useful after a WoL wake: WSL and other per-user things start behind the lock screen.

### ARSO without BitLocker

By default ARSO only works when BitLocker is on. With BitLocker off, `/sg` just boots to the login screen. Allow it anyway (elevated PowerShell):

```powershell
Set-ItemProperty HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System AutomaticRestartSignOnConfig 1 -Type DWord
```

Then turn on **Settings → Accounts → Sign-in options → "Use my sign-in info to automatically finish setting up after an update"**.

Trade-off: without BitLocker, the saved sign-in secret is less protected against someone with physical access to the disk.

### From an SSH button (Bitvise)

Over SSH (Bitvise SSH Server, port 8080), `shutdown /sg` exits with **87** (`ERROR_INVALID_PARAMETER`). Likely cause (not yet confirmed): the session has no interactive desktop, which `/sg` needs. Check with `shutdown /s /f /t 120` then `shutdown /a`: exit 0 confirms it.

To keep `/sg`, run it in the desktop session through a scheduled task (elevated PowerShell, once):

```powershell
Register-ScheduledTask -TaskName "Shutdown sg" -User $env:USERNAME -RunLevel Highest `
  -Action (New-ScheduledTaskAction -Execute shutdown.exe -Argument '/sg /f /t 0')
```

SSH button command:

```
schtasks /run /tn "Shutdown sg"
```
