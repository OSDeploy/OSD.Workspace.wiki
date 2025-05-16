## Documentation

https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install

## Download

[Windows ADK 10.1.26100.2454 (December 2024)](https://go.microsoft.com/fwlink/?linkid=2289980)

[Windows PE add-on for the Windows ADK 10.1.26100.2454 (December 2024)](https://go.microsoft.com/fwlink/?linkid=2289981)

## Winget

Winget install doesn't work when I last tested this so you'll have to use the link above to download the ADK installer, but for reference, I'll leave this last command that at one point used to work.

```powershell
# This does not currently work, but it is left here for reference.
winget install --id Microsoft.WindowsADK -e -v 10.1.26100.2454 --accept-source-agreements --accept-package-agreements --wait --override '/features OptionId.DeploymentTools OptionId.Documentation OptionId.ImagingAndConfigurationDesigner /quiet /ceip off /norestart'
```

### Microsoft Windows ADK WinPE Addon

For some reason Microsoft does not show this in winget anymore, so this will have to do.

```powershell
$Url = 'https://go.microsoft.com/fwlink/?linkid=2289981'
Invoke-Expression "& curl.exe --insecure --location --output `"$env:TEMP\adkwinpesetup.exe`" --url `"$Url`""
Start-Process -FilePath "$env:TEMP\adkwinpesetup.exe" -ArgumentList '/features', 'OptionId.WindowsPreinstallationEnvironment', '/quiet', '/ceip', 'off', '/norestart' -Wait
```