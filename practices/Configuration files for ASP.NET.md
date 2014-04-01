**NOTE:**
>.NET configuration attributes are generally case-sensitive, so if a setting isn't working ensure that you have the correct case.

## Web.config modifications

### Enforcing HTTPS connections

The standard way to force HTTPS connections on a per-application basis is with *URL rewriting*:

```xml
	<system.webServer>
	...
    <rewrite>
      <rules>
        <rule name="HTTPs Redirect" stopProcessing="true">
          <match url=".*" />
          <conditions logicalGrouping="MatchAny">
            <add input="{HTTP_X_FORWARDED_PROTO}" pattern="^https$" negate="true" />
          </conditions>
          <action type="Redirect" url="https://{HTTP_HOST}{REQUEST_URI}" appendQueryString="true" redirectType="Permanent" />
        </rule>
      </rules>
    </rewrite>
	...
	</system.webServer>
```

### Filter unwanted error notifications

The following ELMAH filter rule will stop HTTP 404 notifications and errors caused by common crawlers from being e-mailed:

```xml
<elmah>
	...
    <errorFilter>
      <test>
        <and>
          <or>
            <equal binding="HttpStatusCode" value="404" type="Int32" />
            <regex binding="Context.Request.UserAgent" pattern="googlebot|exabot|msnbot|nutch|bingbot|blekkobot|yandex|robot|linkcheck|indexer|crawler|spider" />
          </or>
          <regex binding="FilterSourceType.Name" pattern="mail" />
        </and>
      </test>
    </errorFilter>
	...
</elmah>
```

## External configuration files

As noted in [[Developing .NET Applications]], ASP.NET projects should store college-specific settings in external configuration files. This article provides guidance for the most common of these files.

### Authentication.config

If the application does not require authentication, either do not include an `authentication` node at all, or set the `mode` to `None`:

```xml
<authentication mode="None"/>
```

`Windows` mode uses built-in Windows logins, etc. If accessing the page with IE, from a Windows computer that the user has already logged in to, the user will be automatically logged in without being prompted. If prompted, the user enters their standard network credentials.

```xml
<authentication mode="Windows"/>
```

**TIP:**
>`Windows` mode does not require a *role provider* be configured (it will automatically work with the default ASP.NET role provider), but is also compatible with the [ActiveDirectoryRoleProvider](https://github.com/BellevueCollege/CtcApi/wiki/CtcApi.Web.Security#wiki-activedirectoryroleprovider) from the [CtcApi](https://github.com/BellevueCollege/CtcApi) when [configured to do so](#rolemanagerconfig).

`Forms` mode directs the user to the specified login page. All authentication (and authorization - e.g. permissions, role membership) needs to be managed by the application. Historically, this has primarily been used with [Jasig CAS](http://www.jasig.org/cas) for a single sign-on experience across applications.

```xml
<authentication mode="Forms">
  <forms loginUrl="https://serverwithloginpage/login" />
</authentication>
```

### RoleManager.config

Applications configured to use Windows authentication automatically know how to query Active Directory to determine Role membership (e.g. membership in an AD group). For applications configured to use Forms authentication (such as those using CAS), ASP.NET must be supplied with a provider that can perform these queries. Such a provider is included in the [CtcApi](https://github.com/BellevueCollege/CtcApi), but needs to be configured with the Active Directory settings for the organization:

```xml
<roleManager enabled="true" defaultProvider="ActiveDirectory">
  <providers>
    <clear />
    <add name="ActiveDirectory" type="CtcApi.Web.Security.ActiveDirectoryRoleProvider" domain="DOMAIN_NAME" groupMode="" connectionString="LDAP://DC=domainpart,DC=domainpart,etc." />
  </providers>
</roleManager>
```

### Error reporting/logging configurations

Following the [[Logging Practices for .NET]] guidance, ELMAH should be configured to both write to the database and send e-mail notifications in response to unhandled Exceptions, while NLog should be configured to send e-mail notifications for log levels of Error and above, and write all log messages to the **Elmah** database.

#### ElmahMail.config

```xml
<errorMail
	from=""
	to=""
	subject=""
	async="true"
	useSsl="true"
/>
```

#### NLog.config

```xml
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      autoReload="true">
 
  <variable name="applicationName" value=""/> 
  <!-- Email notification settings -->
  <variable name="emailRecipients" value=""/> 
  <!-- Database settings -->
  <variable name="dbServer" value=""/>  <variable name="dbName" value="Elmah"/>
  <variable name="dbConnection" value="data source=${dbServer};initial catalog=${dbName};integrated security=SSPI;persist security info=False"/>
 
  <targets>
    <!-- NOTE: The from address is required, and MUST match the account configured in Smtp.config -->
    <target name="emailAlert" xsi:type="Mail"
            enableSsl="true"
            smtpAuthentication="Ntlm"
            from=""
	        to="${emailRecipients}"
	        subject="${applicationName} Error: ${logger}"
	        body="${message}"
            useSystemNetMailSettings="true"
	  />
 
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
      <parameter name="@Message" layout="NLog: ${message}"/>
      <parameter name="@User" layout="${windows-identity}"/>
      <parameter name="@AllXml">
        <layout><![CDATA[<error type="${level}" message="${message:xmlEncode=true}" time="${date:format=o:universalTime=true}"/>]]></layout>
      </parameter>
      <parameter name="@StatusCode" layout="0"/> <!-- only used by ELMAH -->
      <!-- ${longdate} produces a 4-char millisecond, but SQL Server only accepts 3 for DATETIME, so we have to truncate -->
      <parameter name="@TimeUtc" layout="${longdate:universalTime=true:padding=23:fixedlength=true}"/>
    </target>
  </targets>
 
  <rules>
    <logger name="*" minlevel="Info" writeTo="elmahDatabase" />
    <logger name="*" minlevel="Error" writeTo="emailAlert" />
  </rules>
</nlog>
```

#### ElmahAuthorization.config

Controls access to the `elmah.axd` page for viewing application logs.

```xml
<authorization>
  <!-- NOTE: When using CtcApi.Web.Security.ActiveDirectoryRoleProvider do not include the domain -->
  <allow roles="AD_GROUP" />
  <deny users="*" />
</authorization>
```

### Smtp.config

Both the ELMAH and NLog configurations rely on the standard .NET [mailSettings/smtp](http://msdn.microsoft.com/en-us/library/ms164240%28v=vs.110%29.aspx) node being configured.

**NOTE:**
>Enabling **defaultCredentials** causes e-mail to be sent using the Application Pool identity for authentication (via NTLM or Kerberos) with the SMTP server.

```xml
<smtp deliveryMethod="Network" from="">
  <network host="smtp.server.com"
           port="587"
           enableSsl="true"
           clientDomain="DOMAIN_NAME"
           defaultCredentials="true"
  />
</smtp>
```

### Other external configuration files

Other `.config` files the project will likely have include:

+	`ConnectionStrings.config`
+	`AppSettings.config`
+	`Authorization.config` - if permission is required to access the application.

The contents of these files will vary from project to project, but should follow the same structure their associated nodes would in the `Web.config` file.