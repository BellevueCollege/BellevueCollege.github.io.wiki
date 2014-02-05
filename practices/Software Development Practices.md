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

### Design for .NET applications

The current standard for ASP.NET Web applications is [MVC version 3](http://www.asp.net/mvc), with the [Razor view engine](http://www.asp.net/mvc/videos/mvc-3/mvc-3-razor-view-engine).

Some applications still use ASP.NET [Web Forms](http://www.asp.net/web-forms) (instead of MVC). It was previously believed that Microsoft would abandon Web Forms, but that no longer seems to be the case as they've released an updated version which includes many of the features found in MVC.

#### Infrastructure resources

When requesting resources from other departments (e.g. for deployment of a new application), be sure to include the following information:

##### IIS

* URL
* Version of .NET - unless otherwise stated, .NET 4 is assumed.
* "Friendly" *From* address, if desired, if the application sends e-mail
  * Username alias, and
  * Display name

## Implementation

For software applications, *implementation* is the construction of the actual application - including writing code, implementing interfaces, etc.

#### Naming conventions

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

#### Version numbers

(currently under review)

##### Displaying the version

Whenever possible, each application should display its version in an unobtrusive location, where it does not interfere with the overall application design. If this is not possible, include the version in the web application's source - as an HTML comment.

##### Release candidates

*Candidate* releases are designated versions that are believed to be ready for deployment to production - pending approval from QA. To be designated as a *Release Candidate* all assigned bugs/tasks for the target milestone must be resolved/completed. If a release is being pushed to QA in order that recently fixed/implemented functionality can be tested, but there are still active work items in the release backlog, it should **not** be labeled as a Release Candidate.

The Release Candidate label is primarily internal terminology - for use when the team is discussing the different releases. It does not need to be included in the version information displayed within the application.

