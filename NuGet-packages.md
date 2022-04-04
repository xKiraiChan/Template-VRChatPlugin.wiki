The only special detail about this template is its 4 NuGet packages in the `.csproj` file:
- BepInEx.IL2CPP
  - All of the BepInEx core assemblies
- BepInEx.IL2CPP.MSBuild
  - Automatically unhollows the assemblies in `VRC.GameLibs`
- BepInEx.AutoPlugin
  - Adds the `BepinAutoPlugin` attribute and automatically generates a few class fields
- VRC.GameLibs
  - Contains all the dummy output from cpp2il
  - If this is out of date for your game version, please contact [@xKiraiChan](https://github.com/xKiraiChan/)

You can manually add these packages to your project by adding [`https://nuget.bepinex.dev/`](https://nuget.bepinex.dev/) as a package source