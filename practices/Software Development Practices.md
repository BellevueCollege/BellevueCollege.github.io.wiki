This article documents Software Development practices in the context of [Application Lifecycle Management (ALM)](https://en.wikipedia.org/wiki/Application_lifecycle_management) - specifically, the **Research**, **Planning**, **Implementation**, **Deployment** and **Maintenance** stages. Where appropriate, platform-specific needs and practices are called out separately (e.g. PHP, .NET, Wordpress)

## Research

TODO

## Planning

### Source control

Before starting the development process, a remote repository should be created to begin shared source control from the very start. All projects should use Git for source control.

If the project will be shared (with other colleges, etc.) a repository should be created on [Github](http://github.com). Otherwise, contact @johannaAqui, @shawn-bellevuecollege or @jonathanwindle to have one created on our internal server.

## Design

*Software Design* refers not just to the ***U**ser **I**nterface (UI)*,
or even the much broader ***U**ser e**X**perience (UX)* but also which
components make up the overall solution and how they work together. For
example, the following are all design considerations - along with UI and
UX:

-   Does the application need to store data? What will it use to do so?
    XML files? A database?
-   Do users need to interact directly with this application? From
    where, and how will they do so?
-   If the application is an unattended service, how will it be invoked?
    How will it communicate its status?
-   Does the application need to interact with other services? How does
    it do so?
-   Does the application rely on data from other systems? How does it
    get that data? How do we ensure that data is up to date?
-   What platform will the application run on? Why?

Notice that these are mostly questions. When designing a software
application, you should always be able to answer the question, "*why are
we using **this** technology/component/product/approach/etc.?*" You
don't necessarily have to ***defend*** the decision - "*that's what we
know*", "*all the other apps are on this server*", etc. can be perfectly
acceptable answers. The important thing is that somebody thought about
it and made a decision rather than just letting the momentum of the
status quo continue.

### Database design

#### Accessing data from the ODS

If [ODS (private repo)](https://github.com/ctcdev/ods-legacy) data is going to be included directly in the application's database schema, do not query those views directly. Instead create a view in the application's database which returns only the columns you need. Every column included adds overhead to the final query.

```sql
-- Instead of the following call (e.g. in a stored procedure):
 
SELECT * FROM ODS.dbo.vw_Employee
 
-- Create your own view
CREATE VIEW vw_Employee
AS
	SELECT e.AliasName, e.ADUserName
	FROM ODS.dbo.vw_Employee e
 
-- And then use that view
SELECT * FROM vw_Employee
```

### Platform-specific design guides

+	[[Design for .NET Applications|Developing .NET Applications#Project setup & configuration]]

## Implementation

For software applications, *implementation* is the construction of the actual application - including writing code, implementing interfaces, etc.

### Naming conventions

| Type | Style | Notes |
|------|-------|-------|
| **constants** | ALL_CAPS | words separated by underscores |
| **class**/**member**/**global** variables | _leadingUnderscore | [camel-cased](https://en.wikipedia.org/wiki/camelCase) |
| **class**/**struct**/**enum**/etc. | [PascalCase](http://c2.com/cgi/wiki?PascalCase) |  |
| **members** (method/property/etc.) | [PascalCase](http://c2.com/cgi/wiki?PascalCase) |  |

**DO**

+	use descriptive names. 

**DO NOT**

+	start a name with a number.
+	use dashes in names.

### Version numbers

(currently under review)

#### Displaying the version

Whenever possible, each application should display its version in an unobtrusive location, where it does not interfere with the overall application design. If this is not possible, include the version in the web application's source - as an HTML comment.

#### Release candidates

*Candidate* releases are designated versions that are believed to be ready for deployment to production - pending approval from QA. To be designated as a *Release Candidate* all assigned bugs/tasks for the target milestone must be resolved/completed. If a release is being pushed to QA in order that recently fixed/implemented functionality can be tested, but there are still active work items in the release backlog, it should **not** be labeled as a Release Candidate.

The Release Candidate label is primarily internal terminology - for use when the team is discussing the different releases. It does not need to be included in the version information displayed within the application.

### General programming guidelines

#### Session state

Avoid using the HTTP Session State to store large objects, or for long-term storage. Be mindful of the memory space Session State is using and that it does not always work well in a clustered environment.

### Platform-specific implementation guides

+	[[Developing .NET Applications]]

## Deployment

TODO

### Platform-specific deployment guides

+	[[Deploying .NET Applications]]

## Maintenance

TODO

### Platform-specific maintenance guides

+	[[Maintaining .NET Applications]]

