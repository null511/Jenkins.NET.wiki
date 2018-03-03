## Client
Before performing any interactions with Jenkins, a `JenkinsClient` instance must be defined. This will be the base of all Jenkins operations. If your Jenkins node requires authentication, the credentials may be provided as well.

```C#
var jenkinsClient = new JenkinsClient {
    // Local Jenkins instance
    BaseUrl = "http://localhost:8080",
    
    // Optional credentials
    UserName = "...",
    Password = "...",
};

```

**note**: _When using credentials you must provide the Api-Token of the user, not the actual password._

-----

## Jobs
- Build
- BuildWithParameters
- Delete

## Builds
- Get
- GetConsoleOutput
- GetProgressiveText
- GetProgressiveHtml

## Queue
- GetItem

## Artifacts
- Get
