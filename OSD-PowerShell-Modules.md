## Walkthrough Video
Below is a video walkthrough of the steps on this page:

[OSDWorkspace Prerequisites: PowerShell Modules](https://youtu.be/XCraYdzhEoM?si=-y65k4oGvjB3L2rC)

## Quick Setup

In PowerShell 7, install the following modules from the PowerShell Gallery.

```powershell
# The OSDWorkspace PowerShell Module
Install-Module -Name OSD.Workspace -SkipPublisherCheck
```

```powershell
# Required for creating OSDWorkspace help files
Install-Module -Name platyPS -SkipPublisherCheck
```

```powershell
# Used in some of the OSDWorkspace functions
Install-Module -Name OSD -SkipPublisherCheck
```

```powershell
# Optionally used in some of the OSDWorkspace Gallery functions
Install-Module -Name OSDCloud -SkipPublisherCheck
```