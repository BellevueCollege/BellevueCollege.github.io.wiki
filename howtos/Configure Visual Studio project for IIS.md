Sometimes, it is necessary to configure a Visual Studio project to use IIS on the local machine instead of the development web server built into Visual Studio. (e.g. When using the **DotNetCasClient** library to authenticate with CAS). The following instructions explain how to configure an application named _EntryCodes_:

## Modify the project properties

1.	In Visual Studio, right-click on the web application project (i.e. ProjectName.Web) and select Properties.
2.	Go to the Web tab.
3.	Under Servers select Use Local IIS Web server and specify the Project Url (e.g. http://localhost/EntryCodes)
4.	(_Optional_) Click the `Create Virtual Directory` button. 

[[images/VisualStudio-ProjectProperties-WebIIS.png|align=center]]

[[images/AddingVirtualDirectoryToIIS.png|align=right|float]]

If you did not click the `Create Virtual Directory` button, you will need to perform the following steps manually:

## Add virtual folder to IIS

1.	Open Internet _Information Services Manager_ (inetmgr. exe)
2.	Right-click on the **Default Web Site** node and select **Add Virtual Directory...**
3.	Enter the name of the application for the **Alias**. This will become folder in the URL (e.g. _classes_ => http://localhost/classes, _entrycodes_ => http://localhost/entrycodes
4.	For the **Physical path**, browse to and select the _ProjectName_**.Web** folder in your Visual Studio project directory.
5.	Click `OK`. 
