## Walkthrough Video
Below is a video walkthrough of the steps on this page:

[OSDWorkspace Prerequisites: PowerShell Modules](https://youtu.be/XCraYdzhEoM?si=-y65k4oGvjB3L2rC)

## Quick Setup

Run the following from an elevated **PowerShell 7** session to install all required and optional modules:

```powershell
Install-Module -Name OSD.Workspace -SkipPublisherCheck
Install-Module -Name platyPS        -SkipPublisherCheck
Install-Module -Name OSD            -SkipPublisherCheck
Install-Module -Name OSDCloud       -SkipPublisherCheck
```

> **Important:** These commands must be run from **PowerShell 7** (`pwsh`), not Windows PowerShell 5.1. OSD.Workspace requires PowerShell 7.6 or later.

---

## Required Modules

### OSD.Workspace

The primary OSDWorkspace module. All OSDWorkspace functionality is provided by this module.

| Property        | Value                                                                 |
|-----------------|-----------------------------------------------------------------------|
| Current Version | 26.3.25.1                                                             |
| Minimum PS      | 7.6                                                                   |
| PSGallery       | [OSD.Workspace](https://www.powershellgallery.com/packages/OSD.Workspace) |
| Source          | [GitHub](https://github.com/OSDeploy/OSD.Workspace)                  |

```powershell
Install-Module -Name OSD.Workspace -SkipPublisherCheck
```

### platyPS

Used by OSDWorkspace to generate external help files from Markdown. Required for building module documentation.

| Property        | Value                                                        |
|-----------------|--------------------------------------------------------------|
| Current Version | 0.14.2                                                       |
| PSGallery       | [platyPS](https://www.powershellgallery.com/packages/platyPS) |
| Source          | [GitHub](https://github.com/PowerShell/platyPS)              |

```powershell
Install-Module -Name platyPS -SkipPublisherCheck
```

---

## Optional Modules

### OSD

A PowerShell module for Windows deployment used internally by some OSDWorkspace functions.

| Property        | Value                                                  |
|-----------------|--------------------------------------------------------|
| Current Version | 26.2.27.1                                              |
| Minimum PS      | 5.1                                                    |
| PSGallery       | [OSD](https://www.powershellgallery.com/packages/OSD)  |
| Source          | [GitHub](https://github.com/OSDeploy/OSD)              |

```powershell
Install-Module -Name OSD -SkipPublisherCheck
```

### OSDCloud

A PowerShell module for cloud-based OS deployment, used by some OSDWorkspace Gallery functions.

| Property        | Value                                                          |
|-----------------|----------------------------------------------------------------|
| Current Version | 26.3.12.1                                                      |
| Minimum PS      | 5.1                                                            |
| PSGallery       | [OSDCloud](https://www.powershellgallery.com/packages/OSDCloud) |
| Source          | [GitHub](https://github.com/OSDeploy/OSDCloud)                 |

```powershell
Install-Module -Name OSDCloud -SkipPublisherCheck
```

---

## Updating Modules

To update all installed OSD modules to the latest version:

```powershell
Update-Module -Name OSD.Workspace
Update-Module -Name platyPS
Update-Module -Name OSD
Update-Module -Name OSDCloud
```

To check currently installed versions:

```powershell
Get-Module -Name OSD.Workspace, platyPS, OSD, OSDCloud -ListAvailable |
    Select-Object Name, Version | Sort-Object Name
```

---

## Additional Resources

- [OSD.Workspace on PSGallery](https://www.powershellgallery.com/packages/OSD.Workspace)
- [OSD.Workspace on GitHub](https://github.com/OSDeploy/OSD.Workspace)
- [OSD on PSGallery](https://www.powershellgallery.com/packages/OSD)
- [OSDCloud on PSGallery](https://www.powershellgallery.com/packages/OSDCloud)
- [platyPS on PSGallery](https://www.powershellgallery.com/packages/platyPS)