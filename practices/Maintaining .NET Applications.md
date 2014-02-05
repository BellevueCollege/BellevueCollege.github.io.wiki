## Troubleshooting .NET applications

All new .NET apps should include [[ELMAH|Logging Practices for .NET#wiki-elmah]]. Some older apps have not been upgraded yet.

### Application displays an error message

1.	Check the ELMAH log to get more details as to the the specific error.
	1.	The log can be viewed at `https://hostname.bellevuecollege.edu/app-root/elmah.axd` (e.g. the log for the online [Class Schedule](http://www.bellevuecollege.edu/classes) is at `https://www.bellevuecollege.edu/classes/elmah.axd`)
	2.	If the log cannot be viewed using the above address (access is currently limited), all logs are saved to the **Elmah** database.
		+	SELECT from the **ELMAH_Error** table for the **Application** you're troubleshooting. The **applicationName** value is [[defined in the Web.config file of the application|Logging Practices for .NET#wiki-configuring-elmah]].
