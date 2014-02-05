This article covers the standard practices for developing .NET software applications at [Bellevue College](http://www.bellevuecollege.edu/). It is part of the [***Technology Development and Communications*** knowledge base](https://github.com/BellevueCollege/BellevueCollege.github.io/wiki).

At the time of this writing, the vast majority of .NET applications at the college are web-based and run on [ASP.NET](http://www.asp.net).

## Visual Studio

**Current version:** 2012 (*Ultimate* edition is recommended)


### Visual Studio add-ons

+	For Visual Studio 2010 and before, [install the NuGet extension](http://docs.nuget.org/docs/start-here/installing-nuget). ([[NuGet]] is included in Visual Studio 2012 and later.)
+	If you haven't done so already, download and install the [SQL Developer Bundle](https://www.red-gate.com/products/sql-development/sql-developer-bundle/) from Red Gate. The bundle installs hooks to invoke the various tools from within Visual Studio in addition to the following specific features:
	+	[SQL Connect](https://www.red-gate.com/products/sql-development/sql-connect/) adds database project templates.
	+	[SQL Prompt](https://www.red-gate.com/products/sql-development/sql-prompt/) adds [IntelliSense](https://en.wikipedia.org/wiki/IntelliSense), etc. to the SQL editor.

#### Optional add-ons

+	[ReSharper](https://www.jetbrains.com/resharper/) (ver 8.1) is not required, but highly recommended.
+	Visual Studio 2012 comes with support for Git, but [Git Extensions](http://visualstudiogallery.msdn.microsoft.com/8f594baa-e44e-4114-8381-e175ace0fe97) can provide a more wholistic experience - both in and out of Visual Studio.
+	For Visual Studio 2010 and before, install the [Git Source Control Provider](http://visualstudiogallery.msdn.microsoft.com/63a7e40d-4d71-4fbb-a23b-d262124b8f4c/).

### Visual Studio settings

1.	Tabs and indents should be configured as 2 spaces for code files.
	1.	Open Visual Studio.
	2.	Go to **Tools** -> **Options**.
	3.	Under **Text Editor** -> **All Languages** -> **Tabs**.
	4.	Set both the *Tab size* and *Indent size* to `2`.
	5.	Ensure *Insert spaces* is selected.
	6.	Click `OK` to accept the changes and close the dialog box.
2.	[[Add the college's package repository|NuGet#Adding the package source]].

![Screenshot](images/VisualStudio-Options-TabSettings.png)

## Project setup & configuration

The current standard for ASP.NET Web applications is [MVC version 3](http://www.asp.net/mvc), with the [Razor view engine](http://www.asp.net/mvc/videos/mvc-3/mvc-3-razor-view-engine).

Some applications still use ASP.NET [Web Forms](http://www.asp.net/web-forms) (instead of MVC). It was previously believed that Microsoft would abandon Web Forms, but that no longer seems to be the case as they've released an updated version which includes many of the features found in MVC.

### Infrastructure resources

When requesting resources from other departments (e.g. for deployment of a new application), be sure to include the following information:

#### IIS

* URL
* Version of .NET - unless otherwise stated, .NET 4 is assumed.
* "Friendly" *From* address, if desired (if the application sends e-mail)
  * Username alias, and
  * Display name

### Project folders

Each .NET *project* in a Visual Studio *solution* should be named such that it identifies what kind of project it is. For example:

[[images/VisualStudio-ProjectFolders.png|align=right|float]]

+	*ProjectName*.**Web** to denote the web application portion of the product.
+	*ProjectName*.**DB** for the related database project (see Red Gate SQL Tools).
+	*ProjectName*.**WS** for a web service project.

*Unit test* projects should begin with the word *Test* followed by a period, then the name of the project they contain tests for - so that they are grouped together in the Solution View:

+	**Test**.*ProjectName*

[[images/VisualStudio-SolutionFiles.png|align=right|float]]

The folder containing the solution should simply be the *ProjectName*, without any extension. This root folder should contain the hidden `.git` repository folder and the following files:

+	.gitignore - see [[Default .NET gitignore]]
+	.gitattributes - see [[Default .NET gitattributes]]
+	README.md
+	LICENSE.txt (if applicable)

Inside Visual Studio, these should be added to the `Solution Items` folder.

### Build configurations

[[images/VisualStudio-BuildConfigurations.png|align=right|float]]

Each *solution*, and most projects, should have 3 build configurations defined:

+	**Debug** - local, workstation builds.
+	**QA** - builds pushed to QA for testing.
+	**Release** - production releases.

**NOTE**: Visual Studio projects come with the *Debug* and *Release* build configurations by default. You will need to create the *QA* configuration - it is recommended to base it off *Release*. 

### Configuration files

Configuration settings that are specific to the college (e.g. connection strings, server names, AD groups) should be stored in external *.config* files and referenced from the application's primary configuration file (*Web.config* or *App.config*) using the [`configSource`](http://msdn.microsoft.com/en-us/library/system.configuration.sectioninformation.configsource%28v=vs.100%29.aspx) attribute.

> **External configuration files are REQUIRED for any project that will be shared outside the college.** While strongly recommended for in-house applications (it makes the project much easier to share), it is optional for projects that remain in-house.

All external configuration files should:

+	Be placed in a `_configSource` sub-folder.
+	End with the extension *.config*.
+	**NOT** be checked in to source control. (If the naming conventions are followed, the default .gitignore file will take care of this.)
+	Be accompanied by an *EXAMPLE-...config* file which explains how to use it. (This is checked in to source control.)


![Screenshot](images/AspNetProject-ConfigSource.png)

The *ConnectionStrings.config* file for the screenshot above would then contain **only** the `connectionStrings` node:

```xml
<connectionStrings>
  <add name="MyConnection"
           connectionString="Data Source=SERVER_NAME;Initial Catalog=DATABASE_NAME;Integrated Security=True;Pooling=False" 
           providerName="System.Data.SqlClient" />
</connectionStrings>
```

### Web application projects

In addition to the section(s) above, every .NET web application project should also include the following:

+	A [*Custom Error* page](http://www.asp.net/web-forms/tutorials/deployment/deploying-web-site-projects/displaying-a-custom-error-page-cs) - to manage any unhandled/unexpected Exceptions.
	+	Displays a friendly message to the end-user.
	+	Logs error information (see [[Logging Practices for .NET]]).
	+	Optionally allows user to report the error and provide additional information.

[[images/VisualStudio-WebConfigTransforms.png|align=right|float]]

+	[Web.config transformation](http://www.asp.net/mvc/tutorials/deployment/visual-studio-web-deployment/web-config-transformations) files for *QA* and *Release* builds.
+	An appropriately filled out `Properties\AssemblyInfo.cs` file. At a minimum this should include
	+	**AssemblyCompany** - *Bellevue College*
	+	**AssemblyProduct** - Name of the application. No spaces.
	+	**AssemblyCopyright** - Copyright statement.
	+	The current version (same value for the **AssemblyVersion** and **AssemblyFileVersion**)
*	A `_configSource` folder, populated with appropriate [[configuration files|Configuration Files for ASP.NET]].

### Database source control

Using [Redgate](http://www.red-gate.com)'s [SQL Source Control](https://www.red-gate.com/products/sql-development/sql-source-control/), link **the development instance DB** to an existing Git repository - either an empty sub-folder in your existing project repository or create a new, empty repository. *You will also need to be sure to have the location of your Git installation defined in the environment variables for your machine.

To use SQL Source Control from within SQL Server Management Studio, follow these steps:

1.	Open SSMS and expand the **Databases** node.
2.	Right-click on the database you want to add to source control.
2.	Select the *Link Database to Source Control*.
4.	Select **Git** from the list of **Source control systems**.
5.	Enter or browse to the desired Git-controlled folder.
6.	Ensure that the **Shared database** development model is selected.

[[images/AddDBtoGit.jpg|align=center]]

