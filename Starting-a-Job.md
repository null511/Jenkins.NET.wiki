Start a Jenkins Job using an existing [JenkinsClient](Creating-the-Client).

```c#
private JenkinsBuildResult StartJob(JenkinsClient client, string jobName)
{
    return client.Jobs.Build(jobName);
}
```