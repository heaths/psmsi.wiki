The recommend and easiest way to install the [MSI module](https://www.powershellgallery.com/packages/MSI) is using [PackageManagement](https://www.powershellgallery.com/packages/PackageManagement). PackageManagement, formerly known as "OneGet", was [introduced in Windows 10](https://blogs.technet.microsoft.com/packagemanagement/2015/04/28/introducing-packagemanagement-in-windows-10/) and, along with [PowerShellGet](https://www.powershellgallery.com/packages/PowerShellGet), makes finding and installing modules easy. You can also [install it downlevel](https://docs.microsoft.com/powershell/wmf/5.1/install-configure) to Windows 7 SP1 or newer, and it's included with [PowerShell Core](https://github.com/PowerShell/PowerShell).

## Install
Installing this module is easy with PackageManagement:
```powershell
Install-Module MSI -Scope CurrentUser -Force
```
If you want to install this for all users, just drop `-Scope CurrentUser`  (`AllUsers` is the default).

[Introduced in PowerShellGet 1.6
](https://blogs.msdn.microsoft.com/powershell/2017/12/05/prerelease-versioning-added-to-powershellget-and-powershell-gallery/), you can also install prerelease versions to try out and provide [feedback](https://github.com/heaths/psmsi/issues) early:
```powershell
Install-Module MSI -Scope CurrentUser -AllowPrerelease -Force
```

### Automating
One caveat is that the first time you use PowerShellGet, it may prompt to install NuGet and the `-Force` parameter to `Install-Module` will not prevent this. To avoid blocking automation, first install the NuGet provider:
```powershell
Install-PackageProvider NuGet -Force
```

## Upgrade
If you already have the MSI module installed, you can simply upgrade it:
```powershell
Update-Module MSI -Force
```

As with `Install-Module`, you can upgrade to prerelease versions by also passing `AllowPrerelease`.

## Legacy
Before PackageManagement, the easiest way to install the module was the _psmsi.msi_ available from the [releases](https://github.com/heaths/psmsi/releases) page. You can install and upgrade the product using this Windows Installer package, but it only supports Windows PowerShell (not PowerShell Core), and when installed for all users makes changes to the `$env:PSModulePath` which other packages may modify and break.

This package is not recommended and may be removed for future versions of this module.