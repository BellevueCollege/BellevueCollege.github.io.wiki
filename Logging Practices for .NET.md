## Overview

Application logs provide information beyond, and separate from, what is presented to the end-user. The audience for application logs typically includes support personnel at all levels. Well organized and written log data can help with troubleshooting as well as being aware of, and proactive about, problems that occur.

Generally speaking, there are two classifications of log output: Errors and information about what the application is doing. Whenever possible, the code should attempt to anticipate potential errors and respond accordingly. Errors that are not *handled* by the code are referred to as *unhandled* [Exceptions](http://www.c-sharpcorner.com/Blogs/1048/exceptions.aspx). Capturing and reporting such errors requires a different approach than reporting other log information. For this reason, all .NET applications should be using both

-   [ELMAH](https://code.google.com/p/elmah/) to capture, record and notify staff of any unhandled Exceptions, and
-   [NLog](http://nlog-project.org/) (via [Common.Logging](http://netcommon.sourceforge.net/) - a wrapper framework that allows us to seamlessly switch between logging engines without needing to modify code) for all other log output.

### From the coding perspective

Unhandled Exceptions are recorded automatically by ELMAH. All that is required on the development end is to provide an appropriate **customError** configuration so that the user is presented with a friendly error message.

For all other logging output, the developer should call the appropriate method of the **ILog** object:

```csharp
log.Debug("This is my debug message");
log.Warn("This is a {0} message, using String.Format-like syntax.", "warning");
```

**TIP:** One benefit of using the *Common.Logging* framework is that it includes a syntax for eliminating unnecessary calls to the logging engine. The following code will not invoke the **Debug()** method (and thus not incur the memory overhead of doing so) unless the log level is configured to provide *Debug* output:

```csharp
log.Debug(m => m("This is my debug message"));
```

### Standard practices

Both ELMAH and NLog provide a variety of ways to configure, filter and consume log output - without requiring any changes in the code. DevCom has defined the following standard practices for configuring logging:

**In production environments**

-   By default, **Info** messages and above should be written to the common log database.
    -   When troubleshooting an issue, the log level may be temporarily raised in order to obtain more information about what the application is doing, **but should be returned to the default levels as soon as possible.**
-   Log levels of **Error** and above - including unhandled Exceptions - should send an e-mail notification to those who directly support and/or maintain the application.

### Log levels

*Common.Logging*, and most logging frameworks, support 6 ***[levels](https://github.com/nlog/nlog/wiki/Log-levels)*** of log output. From the most serious to the least, they are:

<table>
<tbody><tr>
<th colspan="2">Target
</th><th> Level
</th><th> When to use
</th><th> Example(s)
</th></tr>
<tr>
<th rowspan="6">DB
</th><th rowspan="2">E-mail
</th><th> Fatal
</th><td> An error has occurred that the application cannot reasonably recover from. This level of error typically results in a message to the user suggesting they notify support personnel and/or try again later.
</td><td>
</td></tr>
<tr>
<th> Error
</th><td> Either an <i>Exception</i> occurred - and was handled by the code - or an error occurred but the application was able to reasonably continue.
</td><td> The application might retry a connection.
</td></tr>
<tr>
<td rowspan="4">
</td><th> Warn
</th><td> The application has detected a situation that could result in an error or unexpected behavior later. An <i>Exception</i> may also be logged as a Warning if the developer deems it is not serious enough to cause an actual Error, but should still be noted for troubleshooting purposes.
</td><td> A database query returned multiple records when only one was expected.
</td></tr>
<tr>
<th> Info
</th><td> Information that may be useful to those monitoring the application under normal conditions.
</td><td> An upload has completed. "XX records processed."
</td></tr>
<tr>
<th> Debug
</th><td> Information that may be useful in troubleshooting and/or monitoring application behavior which 1) would be too verbose for Info and does not meet the criteria specified for other levels.
</td><td> "Beginning upload."
</td></tr>
<tr>
<th> Trace
</th><td> e.g. <i>verbose</i>. Every little piece of minutia added in the course of troubleshooting an issue or researching functionality. <b>ALSO</b> any sensitive information (such as authentication credentials) in the rare situations where it may be needed. <b>Never log sensitive information under any other level.</b>
</td><td> Current security context. Output of each iteration of a loop.
</td></tr></tbody>
</table>

## ELMAH

ELMAH is a standard Exception management and logging handler in wide use around the industry. The project site can be found at https://code.google.com/p/elmah/ ([documentation](http://code.google.com/p/elmah/wiki/DotNetSlackersArticle)). In its most basic, default configuration, ELMAH records all *unhandled* Exceptions and provides an interface in which to view them.

**Installation note:**
>Install the package called ***ELMAH***, not the *ELMAH Core Library (no config)*; the former will add all the necessary settings to the **Web.config** file. If you're using ASP.NET MVC there is also an ELMAH package specifically for that framework.

### Configuring ELMAH

The default configuration stores the ELMAH log in memory. Be aware that this means log entries:

+ will not persist accross application restarts.
+ can only be viewed for the server on which they were logged. (Not appropriate for clusters.)

If you decide to continue using the memory log, increasing the default log size is reccommended:

```xml
  <elmah>
    ...
    <errorLog type="Elmah.MemoryErrorLog, Elmah" size="300" />
    ...
  </elmah>
```

Applications deployed to QA or Production should be configured to both write output to the common **Elmah** database and send e-mail notifications, since we are only using it to report unhandled Exceptions:

```xml
  ...
  <elmah>
    ...
    <errorLog	type="Elmah.SqlErrorLog, Elmah" 
				connectionStringName="Elmah.Sql" 
				applicationName="(see notes)"
	/>
	<!-- NOTE: The from address is required, and MUST match the account configured in Smtp.config -->
	<errorMail  to="sample.recipient@bellevuecollege.edu"
    	        from="from.address@bellevuecollege.edu"
        	    subject="Application threw an unhandled Exception"
            	async="false"
	            useSsl="true"
	/>
    ...
  </elmah>
  ...
```

*ApplicationName* and *ApplicationNameQA* are recommended for the **applicationName** attribute.

Notice that the SqlErrorLog references a **connectionStringName**:

```xml
  ...
  <connectionStrings>
    ...
    <add name="Elmah.Sql" connectionString="data source=SERVER_NAME;initial catalog=Elmah;integrated security=True;"/>
    ...
  </connectionStrings>
  ...
```

**If this is a new deployment**, make sure the application pool identity has read/write access to the **Elmah** database.


We also want to filter out errors we have little-to-no control over, so that e-mail recipients don't get flooded with messages they can't do anything about. The following filter rules tell ELMAH not to send e-mail for any HTTP 404 errors or Exceptions caused by bots crawling the site:

```xml
  ...
  <elmah>
    ...
    <errorFilter>
        <test>
          <and>
            <or>
              <equal binding="HttpStatusCode" value="404" type="Int32" />
              <regex binding="Context.Request.UserAgent" pattern="googlebot|exabot|msnbot|nutch|bingbot|blekkobot|yandex|robot" />
            </or>
            <regex binding="FilterSourceType.Name" pattern="mail" />
           </and>
        </test>
    </errorFilter>
    ...
  </elmah>
  ...
```

For more information about, and examples of, filtering ELMAH output see

+ http://code.google.com/p/elmah/wiki/ErrorFiltering
+ [Example of nested boolean rules](http://stackoverflow.com/a/7720547/1058872)

### Security

For security reasons, ELMAH is configured to initially not allow access to the log viewer from remote machines. Once the application is deployed, we want to allow access to support personnel:

```xml
  ...
  <elmah>
    ...
	<!--
		See http://code.google.com/p/elmah/wiki/SecuringErrorLogPages for 
		more information on remote access and securing ELMAH.
	-->
	<security allowRemoteAccess="true" />
    ...
  </elmah>
  ...
  <location path="elmah.axd" inheritInChildApplications="false">
	...
	<system.web>
		<!-- 
			See http://code.google.com/p/elmah/wiki/SecuringErrorLogPages for 
			more information on using ASP.NET authorization securing ELMAH.
		-->
		<authorization>
			<allow roles="AD_GROUP_NAME" />
			<deny users="*" />  
		</authorization>
	</system.web>
	...
  </location>
  ...
```

For more details, see http://code.google.com/p/elmah/wiki/SecuringErrorLogPages

## Common.Logging

If you used [NuGet](http://www.nuget.org/) to add *Common.Logging* and *NLog* to your project, everything should already be configured automatically. For convenience, here are some commonly-referenced documents with regards to *Common.Logging* configuration:

-   [Common.Logging documentation home](http://netcommon.sourceforge.net/documentation.html)
    -   [Basic configuration overview](http://netcommon.sourceforge.net/docs/2.1.0/reference/html/ch01.html#logging-config)
    -   [NLog configurations](http://netcommon.sourceforge.net/docs/2.1.0/reference/html/ch01.html#logging-adapters-nlog)
    -   [Writing log output from code](http://netcommon.sourceforge.net/docs/2.1.0/reference/html/ch01.html#logging-usage)

### Configure for NLog

The following configuration will use an external NLog configuration file from the *\_configSource* folder in the project. **NOTE** that the **factoryAdapter** node specifies **NLog20** - this may need to be manually edited as the [NuGet](http://www.nuget.org/) installer sometimes configures the project for **NLog10**.

If you want to specify the **nlog** configuration in the **Web.config** itself (not recommended), use a **configType** of **INLINE** (see the documentation linked above for more detail).

```xml
  ...
  <common>
    <logging>
      <factoryAdapter type="Common.Logging.NLog.NLogLoggerFactoryAdapter, Common.Logging.NLog20">
        <arg key="configType" value="FILE" />
        <arg key="configFile" value="~/_configSource/NLog.config" />
      </factoryAdapter>
    </logging>
  </common>
  ...
```

### Configure for ELMAH (obsolete)

Applications should be configured to use NLog for logging (see above). This setting is only provided for historical reference.

```xml
  ...
  <common>
    <logging>
      <factoryAdapter type="Common.Logging.Elmah.ElmahLoggerFactoryAdapter, Common.Logging.Elmah">
        <arg key="MinLevel" value="All|Trace|Debug|Info|Warn|Error|Fatal|Off" />
      </factoryAdapter>
    </logging>
  </common>
  ...
```

## NLog

[NLog](http://nlog-project.org/) is a standard logging framework based loosely on [Log4Net](https://logging.apache.org/log4net/) (which, in turn, is based on [Log4j](https://logging.apache.org/log4j)) but with a simpler syntax.

The recommended means of using NLog is through the *Common.Logging* abstraction framework and configuring with an external file. The common practice is to name this file ***NLog.config*** and place it in the ***\_configSource*** folder along with other external config files that hold college-specific settings.

An NLog.config file has the following basic structure (more detail can be found in the [configuration documentation](http://nlog-project.org/wiki/Configuration_file)):

```xml
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

  <targets>
    <target name="target1" ... />
    <target name="target2">
      <!-- target parameters, etc. -->
    </target>
  </targets>

  <rules>
    <logger name="*" minlevel="Info" writeTo="target1" />
  </rules>
</nlog>
```

(TIP: You can omit the *xmlns*, etc. attriubutes of the **nlog** node, but including these provides *[Intellisense](https://en.wikipedia.org/wiki/IntelliSense)* when editing in Visual Studio.)

**targets**
> Each target defines a destination that NLog can write to. A number of [targets](https://github.com/nlog/nlog/wiki/Targets) are supported by NLog (including [Database](https://github.com/nlog/nlog/wiki/Database-target), Windows [EventLog](https://github.com/nlog/nlog/wiki/EventLog-target), [File](https://github.com/nlog/nlog/wiki/File-target), etc.) or you can even write your own.

**rules**
> Each log entry invoked from within the code will be written out to the **target** specified in each rule that matches.

### Formatting log output

NLog uses an inline templating system of [Layout Renderers](https://github.com/nlog/nlog/wiki/Layout-Renderers) - which are assigned to a **Target**'s *[layout](https://github.com/nlog/nlog/wiki/Layouts)* - to define what actually gets written to the log. A number of Layout Renderers are supported, but some of the most common include:

[${message}](https://github.com/nlog/nlog/wiki/Message-Layout-Renderer)  
> The message specified in the code which made the call to write out to the log.

[${level}](https://github.com/nlog/nlog/wiki/Level-Layout-Renderer)  
> The **level** of the log entry (e.g. Fatal, Error, Warn, Info, Debug, Trace)

[${logger}](https://github.com/nlog/nlog/wiki/Logger-Layout-Renderer)  
> The *name* of the logger used to to log the message. Unless otherwise specified (in the code) this defaults to the class wherein the log event was invoked.

[${date}](https://github.com/nlog/nlog/wiki/Date-Layout-Renderer)  
> The current date and time.

Many Layout Renderers also have formatting, etc. options. For example, a UTC datetime can be specified thusly:

    ${date:universalTime=true}

### Variables and custom layouts

NLog also supports *[variables](https://github.com/nlog/nlog/wiki/Configuration-file#wiki-variables)*, which can be used to create custom layouts that can then be used in the same way standard Layout Renderers are. See the samples below for examples of how variables can be used.

### Sample NLog.config targets

The following configuration snippets demonstrate common target configurations used in our applications.

#### Sample NLog database target

This example demonstrates writing to the standard ELMAH database, which is our current standard so that all application logs are stored in the same place.

```xml
  ...
  <variable name="applicationName" value="SampleName"/>

  <!-- Database settings -->
  <variable name="dbServer" value="SAMPLE_SERVER_HOST"/>
  <variable name="dbName" value="Elmah"/>
  <variable name="dbConnection" value="data source=${dbServer};initial catalog=${dbName};integrated security=SSPI;persist security info=False"/>

  <targets>
    <!-- NOTE: We need to force generation of a GUID in the command because SQL doesn't seem to be able to convert from a string -->
    <target name="elmahDatabase" xsi:type="Database"
            dbProvider="mssql"
            connectionString="${dbConnection}"
            commandText="DECLARE @guid UNIQUEIDENTIFIER = NEWID(); EXEC ELMAH_LogError @guid, @Application, @Host, @Type, @Source, @Message, @User, @AllXml, @StatusCode, @TimeUtc"
    >
      <parameter name="@Application" layout="${applicationName}"/>
      <parameter name="@Host" layout="${machinename}"/>
      <parameter name="@Type" layout="${level}"/>
      <parameter name="@Source" layout="${logger}"/>
      <parameter name="@Message" layout="${message}"/>
      <parameter name="@User" layout="${windows-identity}"/>
      <parameter name="@AllXml">
        <layout><![CDATA[<error type="${level}" message="${message}" time="${date:format=o:universalTime=true}"/>]]></layout>
      </parameter>
      <parameter name="@StatusCode" layout="0"/> <!-- only used by ELMAH -->
      <!-- ${longdate} produces a 4-char millisecond, but SQL Server only accepts 3 for DATETIME, so we have to truncate -->
      <parameter name="@TimeUtc" layout="${longdate:universalTime=true:padding=23:fixedlength=true}"/>
    </target>
  </targets>
  ...
```

#### Sample NLog e-mail target

E-mail targets are generally used for notification alerts to support personnel - to alert them that something is wrong and needs attention. For that reason, they are typically configured with a rule that specifies only certain **level** entries are sent.

```xml
  ...
  <variable name="applicationName" value="SampleApplicationName"/>

  <!-- Email notification settings -->
  <variable name="smtpUsername" value="SampleUsername"/>
  <variable name="smtpPassword" value="SamplePassword"/>
  <variable name="fromAddress" value="${smtpUsername}@bellevuecollege.edu"/>
  <variable name="emailRecipients" value="sample.recipient@bellevuecollege.edu"/>

  <targets>
    <!-- NOTE: The from address is required, and MUST match the account configured in Smtp.config -->
    <target name="emailAlert" xsi:type="Mail"
            enableSsl="true"
            from="${fromAddress}"
            to="${emailRecipients}"
            subject="${applicationName} Error: ${logger}"
            body="${message}"
            useSystemNetMailSettings="true"
      />
  </targets>
  ...
```

The **useSystemNetMailSettings** attribute tells NLog to use the SMTP settings specified in the standard .NET [mailSettings/smtp](http://msdn.microsoft.com/en-us/library/ms164240%28v=vs.110%29.aspx) configuration node. This allows us to configure SMTP authentication for the current security context (i.e. under the IIS application pool identity) rather than explicitly supplying credentials, which would be insecure.
