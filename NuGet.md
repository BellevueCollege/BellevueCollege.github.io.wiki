## What is NuGet? 

>"NuGet is a Visual Studio extension that makes it easy to install and update third-party libraries and tools in Visual Studio." - http://www.nuget.org/

NuGet is distributed as an [*extension*](http://odetocode.com/Blogs/scott/archive/2009/10/24/visual-studio-2010-extension-manager.aspx) for Visual Studio 2010, and is bundled with Visual Studio 2013 and above.

## Bellevue College's NuGet packages

The college maintains its own repository of NuGet packages at https://bellevuecollege.edu/dev/, which is used primarily for the deployment and distribution of shared application libraries. At present, the only packages being distributed are the [CtcApi](https://github.com/BellevueCollege/CtcApi).

### Adding the package source

The following instructions assume that you already have NuGet installed; they will add the college repository to your NuGet configuration.

**NOTE:** You only need to perform the following steps once for each installation of Visual Studio.

1.	In Visual Studio, go to *Tools* -> *Library Package Manager* -> *Package Manager Settings*.
2.	In the **Options** dialog, select **Package Sources** under the **Package Manager** node – you should see one available repository; the NuGet official package source (*nuget.org*).
3.	Add a new *package source*, giving it a meaningful **Name** (e.g. `Bellevue College Repository`)
4.	For the **Source**, enter the following URL: `http://bellevuecollege.edu/dev/nuget`
5.	Click `OK` to close the dialog box.

[[images/VisualStudio-NuGetSettings-Source.png|align=center]]

### Using packages in your projects

Once configured, adding packages to your project is easy:

1.	In the *Solution Explorer*, right-click on the **References** node for your project and select *Manage NuGet Packages*.
2.	In the package management dialog, select **Bellevue College** (or the name you gave the package source in the steps above) under the **Online** section (on the left-hand side of the dialog).
3.	Select the package you want to add to your project and click the `Install` button.

## References

+ [NuGet documentation](http://docs.nuget.org/)
