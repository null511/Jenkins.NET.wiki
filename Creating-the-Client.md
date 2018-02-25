Before performing any interactions with Jenkins, a `JenkinsClient` instance must be defined. This will be the base of all Jenkins operations. If your Jenkins node requires authentication, the credentials may be provided as well.

```C#
var jenkinsClient = new JenkinsClient {
    // Local
    BaseUrl = "http://localhost:8080",
    
    // Optional
    UserName = "...",
    Password = "...",
};

```

**note**: _When using credentials, you must provide the Api-Token of the user, not the password._
