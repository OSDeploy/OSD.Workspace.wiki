## Walkthrough Video
Below is a video walkthrough of the steps on this page:

[OSDWorkspace Prerequisites: PowerShell 5.1](https://youtu.be/DAZ5W9n7djk?si=jm7Gu3pnY8pMZQTu)

## Set the Execution Policy to RemoteSigned

Set the execution policy to allow running local and remote scripts:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine -Force
```

## Install the NuGet Package Provider

NuGet is required for interacting with the PowerShell Gallery and managing modules. Install it if not already present:

```powershell
if ($(Get-PackageProvider).Name -notcontains 'NuGet') {
    Install-PackageProvider -Name NuGet -Force -Verbose
}
```

## Trust the PowerShell Gallery

Set the PowerShell Gallery (PSGallery) as a trusted repository to avoid confirmation prompts during module installation:

```powershell
if ((Get-PSRepository -Name 'PSGallery').InstallationPolicy -ne 'Trusted') {
    Set-PSRepository -Name 'PSGallery' -InstallationPolicy Trusted
    Write-Host "PowerShell Gallery (PSGallery) has been set to Trusted."
} else {
    Write-Host "PowerShell Gallery (PSGallery) is already Trusted."
}
```

## Update PowerShellGet

```powershell
Install-Module -Name PowerShellGet -Force -Scope AllUsers -AllowClobber -SkipPublisherCheck -Verbose
```

## Update PackageManagement

This should have been updated as part of PowerShellGet, but if you encounter issues, you can run the following command to ensure it is up to date:

```powershell
Install-Module -Name PackageManagement -Force -Scope AllUsers -AllowClobber -SkipPublisherCheck -Verbose
```
