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

#### ARM and Qemu not supported

Running an ARM image in QEMU is not supported.  
This in a .NET Core requirement.
https://github.com/dotnet/dotnet-docker/blob/b311acc7317d56f0ad16cc17b45d552503871bc4/samples/dotnetapp/README.md#build-an-image-for-arm32-and-arm64
![image](https://user-images.githubusercontent.com/10873629/88831409-28e1db00-d184-11ea-98ae-780ecd688e0b.png)