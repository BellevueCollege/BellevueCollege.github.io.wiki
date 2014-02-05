Application logs provide information beyond, and separate from, what is presented to the end-user. The audience for application logs typically includes support personnel at all levels. Well organized and written log data can help with troubleshooting as well as being aware of, and proactive about, problems that occur.

Generally speaking, there are two classifications of log output: Errors and information about what the application is doing. **Whenever possible, the code should attempt to anticipate potential errors and respond accordingly.** Errors that are not *handled* by the code are referred to as *unhandled* [Exceptions](http://www.c-sharpcorner.com/Blogs/1048/exceptions.aspx). Capturing and reporting such errors requires a different approach than reporting other log information.

## Standard practices

Both ELMAH and NLog provide a variety of ways to configure, filter and consume log output - without requiring any changes in the code. DevCom has defined the following standard practices for configuring logging:

**In production environments**

-   By default, **Info** messages and above should be written to the common log database.
    -   When troubleshooting an issue, the log level may be temporarily raised in order to obtain more information about what the application is doing, **but should be returned to the default levels as soon as possible.**
-   Log levels of **Error** and above - including unhandled Exceptions - should send an e-mail notification to those who directly support and/or maintain the application.

## Log levels

Most logging frameworks, support 6 ***[levels](https://github.com/nlog/nlog/wiki/Log-levels)*** of log output. From the most serious to the least, they are:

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
