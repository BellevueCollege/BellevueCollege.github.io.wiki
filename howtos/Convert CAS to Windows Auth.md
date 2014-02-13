Prior to early 2014, many college ASP.NET applications used [Jasig CAS](http://www.jasig.org/cas) for Single Sign-on (SSO). This guide covers how to remove CAS from these applications and replace it with standard Windows Authentication.

## Step 1: Remove the client library

CAS was added to these projects with [NuGet](https://www.nuget.org/), so simply use the package manager to remove the **DotNetCasClient** library. In Visual Studio:

[[images/VisualStudio-PackageMan-DotNetCasClient.png|align=center]]

1.	Open the NuGet package manager.
1.	Expand the *Installed packages* node and select *All*.
1.	Find **DotNetCasClient** in the list and click its `Uninstall` button.
1.	After NuGet has uninstalled the library, remove all associated settings from the **Web.config**:
	2.	Remove the `casClientConfig` node.
	2.	**Leave** the `roleManager` node. (Some classes in the [CtcApi](https://github.com/BellevueCollege/CtcApi) still have [a direct dependency](https://github.com/BellevueCollege/CtcApi/issues/20) on the [ActiveDirectoryProvider](https://github.com/BellevueCollege/CtcApi/blob/dev/CtcApi/Web/Security/ActiveDirectoryRoleProvider.cs) that ships with it.)

## Step 2: Change the authentication mode

In the **Web.config** (or external **Authentication.config**) file, modify the `authentication` node to use *Windows* `mode`:

```xml
...
<authentication mode="Windows">
  ...
</authentication>
...
```

## Step 3: Configure IIS

The steps above configure the application for Windows Authentication, but the server also needs to be configured to support it. The following instructions are for IIS 8, running under Windows 8:

1.	Open `inetmgr.exe`
1.	Select the application node in the tree to the left.
1.	In the center pane, select the *Features view* tab and then double-click *Authentication* (in the IIS group).
1.	Ensure that **Windows Authentication** and **Basic Authentication** (for browsers that do not support NTLM) are `Enabled`.
1.	Restart IIS. (May not be necessary, but I always do it for good measure.)
