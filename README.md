[![license](https://img.shields.io/github/license/plus3it/windows-update-agent-formula.svg)](./LICENSE)

# windows-update-agent-formula
Salt formula to manage the configuration of the Windows Update Agent


## Available States

-   [windows-update-agent](#windows-update-agent)


### windows-update-agent

Configure the registry entries associated with the Windows Update Agent.
* Microsoft describes the Server 2008 configuration-items' relevant registry
entries in the [Configure Automatic Updates using Registry Editor](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/dd939844(v=ws.10))
"previous versions" Microsoft Learn document.
* Microsoft describes the Server 2016, 2019, 2022 and 2025 configuration-items'
relevant registry entries in the [Configure Automatic Updates using Registry Editor](https://learn.microsoft.com/en-us/windows/deployment/update/waas-wu-settings)
"current versions" Microsoft Learn document.


## Configuration

This formula uses pillar to configure all the relevant registry entries. If no
pillar settings are configured, then the formula by default will do nothing.


### windows-update-agent:lookup:remove-undefined-keys

If this setting is set to `True`, then the formula will remove any registry
entry that is either not present in pillar or that is undefined (`''`). This
causes Windows to resume the default behavior for the corresponding registry
key(s).

>*Default*: `False`

**Example**:

```
windows-update-agent:
  lookup:
    remove-undefined-keys: True
```


### windows-update-agent:lookup:registry

This is a dictionary of all the registry keys and subkeys that can be
configured by this formula. Detailed descriptions of the registry entries can
be found in the previously-linked Microsoft Learn articles. If none of the
pillar settings have a value, by default the formula will do nothing.  To
remove undefined keys, see the configuration setting
[remove-undefined-keys](#windows-update-agentlookupremove-undefined-keys).

**Example -- Utilize an internal WSUS server for updates**:
>Note the three settings below that have defined values...

```yaml
windows-update-agent:
  lookup:
    registry:
      'HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows\WindowsUpdate':
        AcceptTrustedPublisherCerts: ''
        DisableWindowsUpdateAccess: ''
        ElevateNonAdmins: ''
        TargetGroup: ''
        TargetGroupEnabled: ''
        WUServer: 'https://wsus.example.com'
        WUStatusServer: 'https://wsus.example.com'
      'HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer':
        DisableWindowsUpdateAccess: ''
      'HKEY_LOCAL_MACHINE\SYSTEM\Internet Communication Management\Internet Communication':
        NoWindowsUpdate: ''
      'HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Policies\WindowsUpdate':
        DisableWindowsUpdateAccess: ''
      'HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows\WindowsUpdate\AU':
        AlwaysAutoRebootAtScheduledTime: ''
        AlwaysAutoRebootAtScheduledTimeMinutes: ''
        AUOptions: ''
        AutoInstallMinorUpdates: ''
        DetectionFrequency: ''
        DetectionFrequencyEnabled: ''
        NoAutoRebootWithLoggedOnUsers: ''
        NoAutoUpdate: ''
        RebootRelaunchTimeout: ''
        RebootRelaunchTimeoutEnabled: ''
        RebootWarningTimeout: ''
        RebootWarningTimeoutEnabled: ''
        RescheduleWaitTime: ''
        RescheduleWaitTimeEnabled: ''
        ScheduledInstallDay: ''
        ScheduledInstallTime: ''
        UseWUServer: '1'
```

**Example -- Utilize the public Windows Update servers for updates**:

```yaml
windows-update-agent:
  lookup:
    registry:
      'HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows\WindowsUpdate\AU':
        NoAutoUpdate: '0'
        AUOptions: '4'
        ScheduledInstallEveryWeek: '1'
        ScheduledInstallDay: '0'
        ScheduledInstallTime: '0'
        UseWUServer: '0'
        NoAutoRebootWithLoggedOnUsers: '1'
      'HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\WindowsUpdate\Orchestrator':
        InstallAtShutdown: '1'
        ScanBeforeInitialLogonAllowed: '1'
        UsoDisableAADJAttribution: '0'
```

In the above:
* The `HKLM...WindowsUpdate\AU` registry key-path defines _when_ scheduled updates are done:
    * Use of the `ScheduledInstall*` keys are enabled by setting the `AUOptions` key's value to `4`
    * Periodic updates are enabled via the `ScheduledInstallEveryWeek` key's (boolean) value
    * Check-runs happen daily via the `ScheduledInstallDay` key's (numeric, `0` through `7`) value
    * Check-runs happen (relative to the system's timezone) at midnight via the `ScheduledInstallTime` key's (numeric, `0` through `23`) value
* The `HKLM...WindowsUpdate\Orchestrator` registry key-path defines when additional, non-scheduled updates may be done:
    * Users are prompted to install any pending updates at shutdown via the `InstallAtShutdown` key's (boolean) value
    * Available updates are allowed to be applied before any person ever logs into the system via the `ScanBeforeInitialLogonAllowed` key's (boolean) value
