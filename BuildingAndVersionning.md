### Build

In order to build the solution we need the following files in `lib/umbraco`:
* `businesslogic.dll`
* `interfaces.dll`
* `umbraco.dll`
* `Umbraco.Core.dll`
* `Newtonsoft.Json.dll`

These files should match the target Umbraco version.

Because we're building a [Visual Studio Extensions](http://msdn.microsoft.com/en-us/library/dd885119.aspx) you will need to install the proper [Visual Studio SDK](http://msdn.microsoft.com/en-us/library/bb166441.aspx), or else Visual Studio will complain that *Zbu.ModelsBuilder.CustomTool\Zbu.ModelsBuilder.CustomTool.csproj: The application which this project type is based on was not found*.

Then the solution should just build.

### Versionning

When creating a new version, follow these steps:

Edit `Zbu.ModelBuilder\Properties\CommonInfo.cs` and set the assembly-level attributes. There are instructions in that file.

Edit `Zbu.ModelBuilder.AspNet\package.xml` and set the Umbraco version requirement.

Edit `Zbu.ModelBuilder.CustomTool\source.extension.vsixmanifest` and set the identity version, which should be the value of `AssemblyVersion` from `CommonInfo.cs`.

Edit `Zbu.ModelBuilder\Compatibility.cs` and set the client/server compatibility infos. Bump the `MinClientVersionSupportedByServer` when the server breaks compatibility. Bump `MinServerVersionSupportingClient` when appropriate (see notes in the file).