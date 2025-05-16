[Visual Studio Code Setup](https://code.visualstudio.com/docs/setup/windows)

```powershell
# Visual Studio Code
winget install -e --id Microsoft.VisualStudioCode
```

```powershell
# Visual Studio Code (with recommended options)
winget install -e --id Microsoft.VisualStudioCode --override '/SILENT /mergetasks="!runcode,addcontextmenufiles,addcontextmenufolders,associatewithfiles,addtopath"'
```

```powershell
# Visual Studio Code Insiders
winget install -e --id Microsoft.VisualStudioCode.Insiders
```

```powershell
# Visual Studio Code Insiders (with recommended options)
winget install -e --id Microsoft.VisualStudioCode.Insiders --override '/SILENT /mergetasks="!runcode,addcontextmenufiles,addcontextmenufolders,associatewithfiles,addtopath"'
```