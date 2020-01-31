To compile you will need .NET Core 3.1 SDK and optionally Visual Studio 2019.  
***
### Visual Studio 2019
You can build it very easy. Open the solution, then press `Build` and then `Publish` buttons.

### .NET Core CLI
Open command prompt, move to solution folder and there run selected commands:
* `dotnet restore`;
* `dotnet build -c Release`;
* `dotnet publish -c Release`;
***
As result of this steps it will create everything you need to run bot in `bin\Release\netcoreapp3.1\publish\FrameworkDependentExe` folder.