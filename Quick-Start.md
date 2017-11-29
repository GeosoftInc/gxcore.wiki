### Configuration

Select a __[Release](https://github.com/GeosoftInc/gxcore/releases)__ and download the source code compressed file.  Extract to a folder (e.g. ___c:\geosoft_code\gxcore___) on your system. This will contain the following sub-folders:

   | Folder | Content |
   |:------:| ------- |
   | ___examples___ | C and C++ source code examples |
   | ___include___ | C and C++ header files |
   | ___lib___ | link libraries |
   | ___redist___ | redistributable dll files to include with your programs |

The `build.proj` and `env.targets` files contain [MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild) scripts that  can be used to build the examples or launch Visual Studio with the correct environments defined.

[Visual Studio Community 2017](https://www.visualstudio.com/downloads/) is recommened for developers that do not yet have access to Visual Studio. It should also be possible to build using other toolsets (e.g. MingW), but this is neither tested nor supported.

The MSBuild scripts require [the MSBuild Extension Pack](http://www.msbuildextensionpack.com/).

The commands are intended to be executed under the [Developer Command Prompt for Visual Studio](https://docs.microsoft.com/en-us/dotnet/framework/tools/developer-command-prompt-for-vs)

### GXC Build
To build GX files for certain examples the build scripts assumes that a __[GXC Release](https://github.com/GeosoftInc/gxc/releases)__ is  available in the parent directory of the, (e.g. ___c:\geosoft_code\gxc___).

### Commandline Build
```
msbuild
```

### Launch Visual Studio
```
msbuild /t:StartDevEnv
```
Then open `examples\examples.sln`.
