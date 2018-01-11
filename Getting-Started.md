GoRogue is a .NET Standard library, and as such, can be used with .NET projects running on either a .NET Framework implementation (including Mono), or .NET Core.  The library is distributed as a NuGet package, so installation is exactly like that of any other NuGet package.  Instructions below outline the process for popular platforms and IDEs.

# Windows
## .NET Framework
On Windows, setup is easiest using Visual Studio Community 2017, which can be downloaded for free [here](https://www.visualstudio.com/downloads/).  With Visual Studio installed, perform the following steps:
1. Open Visual Studio, and select **File->New->Project...***.  From templates, choose **Visual C#->Console App (.NET Framework**.  Note that any other .NET Framework project type should also suffice.
(Picture coming soon)
2. Give the project any name and location you want, and click OK.
3. Next, we must add the NuGet package.  Right click on the project in the Solution explorer, and choose Manage NuGet Packages.
(Picture coming soon)
4. Ensure the the **Browse** tab is selected, and that Package Source is set to nuget.org, then search "GoRogue".  Install the package.
(Picture coming soon)
5. Replace the Main function in Program.cs with the following:

```C#
static void Main(string[] args)
{
    System.Console.WriteLine(GoRogue.Coord.Get(1, 2));
    // Used to stop window from closing until a key is pressed.
    int c = System.Console.Read();
}
```

6. Run the project and you should see the coordinate printed out.
(Picture coming soon)

## .NET Core
Setting GoRogue up in a .NET Core project is virtually identical to the .NET Framework instructions above, and also easiest using Visual Studio Community 2017, which can be downloaded for free [here](https://www.visualstudio.com/downloads/).  With Visual Studio installed, perform the following steps:
1. Open Visual Studio, and select **File->New->Project...***.  From templates, choose **Visual C#->Console App (.NET Core**.  Note that any other .NET Core project type should also suffice.
(Picture coming soon)
2. Give the project any name and location you want, and click OK.
3. Next, we must add the NuGet package.  Right click on the project in the Solution explorer, and choose Manage NuGet Packages.
(Picture coming soon)
4. Ensure the the **Browse** tab is selected, and that Package Source is set to nuget.org, then search "GoRogue".  Install the package.
(Picture coming soon)
5. Replace the Main function in Program.cs with the following:

```C#
static void Main(string[] args)
{
    System.Console.WriteLine(GoRogue.Coord.Get(1, 2));
    // Used to stop window from closing until a key is pressed.
    int c = System.Console.Read();
}
```

6. Run the project and you should see the coordinate printed out.
(Picture coming soon)

#Linux
###.NET Framework
On Linux distributions, a .NET Framework project can be compiled using Mono, is easiest created with MonoDevelop.  Installation instructions for Mono and MonoDevelop can be found [here](http://www.mono-project.com/download/#download-lin). (TO BE CONTINUED)