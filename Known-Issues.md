# Known Issues

## PowerShell

### `Start-Process`

There is no `-verb` on the `Start-Process` cmdlet.

## NanoServer Release Notes

### General

NanoServer is affected by changes to the user subsystem.  See [known issues with nano-server][user-subsystem-issue].

### PowerShell Get 

#### Only works with CurrentUser Scope

Due to [known issues with the nano-server][user-subsystem-issue],
you must specify `-Scope CurrentUser` when using `Install-Module`.  Example:

```powershell
Install-Module <ModuleName> -Scope CurrentUser
```

#### May require `-SkipPublisherCheck`

PowerShell get uses an API to verify signing that is unavailable on nanoserver.  You may have to run the command with the following paramaters to get certain modules to install:

```powershell
Install-Module -Name Pester -Force -SkipPublisherCheck
```

[user-subsystem-issue](https://github.com/Microsoft/Virtualization-Documentation/blob/live/virtualization/windowscontainers/quick-start/Insider-Known-Issues.md#build-16237)