## Walkthrough Video
Below is a video walkthrough of the steps on this page:

[OSDWorkspace Prerequisites: Microsoft Deployment Toolkit](https://youtu.be/yIQdbqvqoxA?si=xNB-yhyy3cPbP321)

## Quick Setup

```powershell
# Install Microsoft Deployment Toolkit
winget install --id Microsoft.DeploymentToolkit -e --accept-source-agreements --accept-package-agreements
```

## Documentation

https://learn.microsoft.com/en-us/intune/configmgr/mdt/

## Download

https://aka.ms/mdtdownload

## Winget

### Show all available versions
```powershell
winget show --id Microsoft.DeploymentToolkit --versions
```

### Install latest version

```powershell
winget install --id Microsoft.DeploymentToolkit -v 6.3.8456.1000 -e
# --accept-source-agreements
# --accept-package-agreements
```

## Bugfix

### Windows PE x86 MMC snap-in error

```powershell
$path = 'C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\x86\WinPE_OCs'
New-Item -Path $path -ItemType Directory -Force | Out-Null
```
