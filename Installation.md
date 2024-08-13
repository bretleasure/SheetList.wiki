## [Download and Install from the Autodesk App Store](https://apps.autodesk.com/INVNTOR/en/Detail/Index?id=5342673156831821071&appLang=en&os=Win64)

### Install from GitHub
1. Download the SheetListAddin-vX.X.X.zip file from the latest release
   * There are two versions available to download from GitHub. A .NETFramework 4.7.2 (net472) version and a .NET 8 (net8) version. The .NET 8 version will only work with Inventor 2025 and newer, whereas the .NETFramework 4.7.2 version will work with all Inventor versions. 
   * If you are unfamiliar with what .NETFramework or .NET 8 is, just use the .NETFramework version
2. Unzip the contents into `C:\ProgramData\Autodesk\ApplicationPlugins`
3. First time starting Inventor the Addin may need to be unblocked.
   * Go to Tools Tab > Options Panel > Add-ins
     * Find the addin in the Available Add-Ins list and select it. Then Uncheck the *Block* checkbox and check *Load/Unloaded* and *Load Automatically*

## If using the Addin's API outside of iLogic:

The SheetList.dll needs to be added as a reference to your project

* NuGet package available on [NuGet.org](https://www.nuget.org/packages/SheetList) and [GitHub Packages](https://github.com/bretleasure/SheetList/pkgs/nuget/SheetList)
