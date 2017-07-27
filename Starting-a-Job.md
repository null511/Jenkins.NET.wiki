```c#
private JenkinsBuildResult StartJob(JenkinsClient client, string jobName)
{
    return client.Jobs.Build(jobName);
}
```