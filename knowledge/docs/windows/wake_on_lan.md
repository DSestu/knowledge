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
