All source code and build files can be found in the [Keyczar](https://github.com/jbtule/keyczar-dotnet/tree/master/Keyczar) directory of the repository. You can clone a copy of the repository using:
```
   git clone --recursive https://github.com/jbtule/keyczar-dotnet.git
```
# Visual Studio

Official binaries for Keyczar dotnet are build with Visual Studio 2012, but to maintain msbuild and mono compatibility it uses a 2010 solution file format and should work fine from Visual Studio 2010. 

# Mono

The trick to building in mono is getting the NuGet dependencies to download. The later the version of mono the more likely that the included `MonoDevelopRestoreNuGet.sh` script will work out of the box. If you have trouble there are some other steps that can be done.

 - If you get a security, authentication or encryption error, run `mozroots --import --sync` it updates the root ssl certificates for mono.
 - If you get an error `Could not load type...` your version of Mono is missing `Microsoft.Build.dll` you can get it by either updating it to the latest version of mono or copying it from the latest version of mono.
 - If you get an error "Object reference not set to an instance of an object" or null warning, just run the script again.

After the nuget packages are restored, just simply open the `Keyczar.sln` in MonoDevelop and build, or from the shell with `export EnableNuGetPackageRestore=true` use `xbuild Keyczar.sln` 

# Continuos Integration

For building on [Travis CI](https://travis-ci.org/jbtule/keyczar-dotnet) which is always on a fresh image of Ubuntu, the follow steps are taken.

 1. Mono development tools are installed: `$ sudo apt-get install -qq mono-devel`
 1. Change to the solution directory: `$ cd dotnet/Keyczar/`
 1. Run mozroots and nuget with local copy of Microsoft.Build.dll: `$ .ci/RestoreNugetPackages.sh`
 1. Build the solution: `$ xbuild Keyczar.sln`
 1. Run unit tests in alphabetical order: `$ .ci/RunNUnit.sh`

# Unit Testing

Some of the unit tests data is pulled in with a git submodule and some is created by tests that are later checked against. If you cloned with the `--recursive` flag and your test runner runs the tests in alphabetical order there isn't a problem. If you forget the `--recursive` flag, run `git submodule init`. If your [Nunit](http://nunit.org) test runner doesn't run in alphabetical order, you can run these specific test categories in the following order.

 1. **include:**Create **exclude:**SecondRun
 1. **include:**SecondRun
 1. **exclude:**Create

if you do any profiling like code coverage you can exclude the category *Performance* too.

 1. **exclude:**Create,Performance